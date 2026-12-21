# syntax=docker/dockerfile:1

# ---------- Stage 1: css (throwaway, only the CSS file leaves) ----------
FROM debian:bookworm-slim AS css

ARG TARGETARCH
ARG TAILWIND_VERSION=v4.3.0

RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*

RUN case "$TARGETARCH" in \
      amd64) A=x64 ;; \
      arm64) A=arm64 ;; \
      *) echo "unsupported arch: $TARGETARCH" && exit 1 ;; \
    esac \
 && curl -fsSL -o /usr/local/bin/tailwindcss \
    "https://github.com/tailwindlabs/tailwindcss/releases/download/${TAILWIND_VERSION}/tailwindcss-linux-${A}" \
 && chmod +x /usr/local/bin/tailwindcss

WORKDIR /src
# Tailwind v4 scans the working directory for class names.
# Copy everything that can contain classes: templates, JS, and Python (form widgets).
COPY templates/ templates/
COPY static/ static/
COPY apps/ apps/
RUN tailwindcss -i static/css/input.css -o static/css/output.css --minify


# ---------- Stage 2: builder (Python deps + collectstatic) ----------
FROM python:3.13-slim AS builder

COPY --from=ghcr.io/astral-sh/uv:0.9 /uv /bin/

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never

WORKDIR /app

RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --frozen --no-install-project --no-dev

COPY . .
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev

# Fresh CSS from stage 1 replaces whatever output.css was in the repo
COPY --from=css /src/static/css/output.css static/css/output.css

# input.css is Tailwind source (it has @import "tailwindcss"), not something
# browsers should load. Remove it so collectstatic doesn't try to process it.
RUN rm -f static/css/input.css

# collectstatic only needs settings to load, not a real DB or real secrets.
# If it fails with UndefinedValueError, add that variable here.
RUN SECRET_KEY=build-only-not-real \
    DEBUG=False \
    ALLOWED_HOSTS=localhost \
    POSTGRES_DB=build POSTGRES_USER=build POSTGRES_PASSWORD=build \
    POSTGRES_HOST=localhost POSTGRES_PORT=5432 \
    /app/.venv/bin/python manage.py collectstatic --noinput

# ---------- Stage 3: runtime ----------
FROM python:3.13-slim AS runtime

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PATH="/app/.venv/bin:$PATH"

RUN groupadd --system app && useradd --system --gid app --no-create-home app

WORKDIR /app
COPY --from=builder --chown=app:app /app /app

USER app
EXPOSE 8000

CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "3"]