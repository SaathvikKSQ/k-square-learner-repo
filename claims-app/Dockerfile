# Day 1 solution: production-ready image.
# - multi-stage build: compile/install in stage 1, ship only what runs in stage 2
# - small base image (python:3.12-slim instead of the full python:3.12)
# - only the files the app needs are copied (see .dockerignore)
# - runs as a non-root user (appuser)
# - HEALTHCHECK so Docker can tell if the app is alive

# ---- Stage 1: build ----
FROM python:3.12-slim AS build

WORKDIR /build
COPY requirements.txt .
# Install into a separate folder so stage 2 can copy just the packages.
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ---- Stage 2: run ----
FROM python:3.12-slim

WORKDIR /app
# Bring over only the installed packages (no pip cache, no build tools).
COPY --from=build /install /usr/local

# Copy only the code the app runs.
COPY app ./app
COPY scripts ./scripts

# Run as a normal user, not root.
RUN useradd --create-home appuser
USER appuser

EXPOSE 8000

# The slim image has no curl, so check health with Python.
HEALTHCHECK --interval=30s --timeout=3s CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)" || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

