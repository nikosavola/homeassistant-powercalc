# syntax=docker/dockerfile:1

ARG FINAL_STAGE=runtime

# Pinned to the tag's multi-arch index digest (resolved 2026-08-08 via the
# registry v2 API: `GET /v2/library/node/manifests/24-alpine`) so a tag
# repush can't silently swap the base image out from under the build.
FROM node:24-alpine@sha256:d32cdf619f63fe0471182d08996dd516c6275bb5fd31ae06e55a570bd9e1ad43 AS frontend-build

WORKDIR /frontend

COPY frontend/package.json frontend/package-lock.json ./
RUN npm ci --ignore-scripts

COPY frontend/ ./
RUN npm run typecheck && npm test -- --run && npm run build

# Pinned to the tag's multi-arch index digest (resolved 2026-08-08 via the
# registry v2 API: `GET /v2/library/python/manifests/3.14-slim`).
FROM python:3.14-slim@sha256:a7fb1e634c4a578f9e0bd6327f11a3cde11b7a9395f48e24360c0988bcc5c2bc AS python-runtime

# Install uv. Pinned to the tag's multi-arch index digest (resolved
# 2026-08-08 via the registry v2 API: `GET /v2/astral-sh/uv/manifests/0.12.1`
# against ghcr.io).
COPY --from=ghcr.io/astral-sh/uv:0.12.1@sha256:cf4eedcaa81655197f625739489effcbe71b61ceb1506f332c3facae5deceded /uv /uvx /bin/

WORKDIR /app

# Dedicated non-root user for the ha-app and runtime final stages below.
# Fixed by useradd's default allocation (uid/gid 1000, the first non-system
# id on this base image). Everything up to each final stage still runs as
# root so apt-get/uv sync can write freely; each final stage chowns /app (and
# any directories it writes to) to this user immediately before USER drops
# privileges for the actual running process.
RUN useradd -m appuser

# Install locked third-party dependencies before copying the project. Source
# changes can then reuse this expensive layer.
COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-build --no-install-project

# Use the managed environment in every final image and dependency stage.
ENV PATH="/app/.venv/bin:$PATH"

FROM python-runtime AS ha-app-dependencies

RUN uv sync --locked --no-build --extra app --no-install-project

FROM python-runtime AS cli-dependencies

RUN apt-get update && apt-get install -y libgl1 tesseract-ocr && rm -rf /var/lib/apt/lists/* \
    && uv sync --locked --no-build --extra cli --extra ocr --no-install-project

FROM ha-app-dependencies AS ha-app

ARG POWERCALC_GITHUB_CLIENT_ID

# Copy only the project inputs needed by the final images. In particular,
# local credentials, measurement output, tests, and frontend tooling stay out.
COPY README.md .VERSION ./
COPY measure/ ./measure/
RUN uv sync --locked --extra app

# Serve the compiled frontend from the Home Assistant app image.
COPY --from=frontend-build /frontend/dist /app/measure/static

ENV POWERCALC_MEASURE_DATA_ROOT=/data
ENV POWERCALC_GITHUB_CLIENT_ID=${POWERCALC_GITHUB_CLIENT_ID}

EXPOSE 8099

# The Supervisor restarts the app when the container reports unhealthy. A
# restart aborts an active measurement session, which is preferable to
# leaving a hung app running unattended.
HEALTHCHECK --interval=60s --timeout=10s --start-period=30s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8099/health', timeout=5)"]

# Own the app directory and pre-create the Supervisor-managed /data mount
# point so it is already writable by the unprivileged user if the volume is
# initialized from this image's content. A host bind mount with different
# ownership overrides this and the Supervisor/operator must grant appuser
# (uid/gid from the `useradd -m appuser` step above) write access to it
# instead; this repo has no Supervisor instance to verify that case against.
RUN mkdir -p /data && chown -R appuser:appuser /app /data

USER appuser

ENTRYPOINT ["python", "-m", "measure.ha_app.main"]
CMD ["--host", "0.0.0.0", "--port", "8099", "--data-root", "/data"]

FROM cli-dependencies AS runtime

# Install direct-device and OCR capabilities only in the standalone CLI image.
# The Home Assistant image stays limited to its entity-based adapters.
COPY README.md .VERSION ./
COPY measure/ ./measure/
RUN uv sync --locked --extra cli --extra ocr

# Own the app directory, including the export/ and .persistent/ directories
# that the README's `docker run -v $(pwd)/export:/app/export -v
# $(pwd)/.persistent:/app/.persistent` examples bind-mount, so they are
# writable by the unprivileged user below. A host directory bind-mounted
# with different ownership overrides this; callers hitting a permission
# error should `chown` the host path to match appuser's uid/gid or add
# `--user "$(id -u):$(id -g)"` to their `docker run`.
RUN mkdir -p /app/export /app/.persistent && chown -R appuser:appuser /app

USER appuser

ENTRYPOINT ["python", "-m", "measure.measure"]

# Preserve the standalone CLI as the local default while allowing builders
# without a target option to select the Home Assistant stage.
FROM ${FINAL_STAGE} AS final
