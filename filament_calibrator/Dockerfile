# Calibrador como addon de Home Assistant.
# Base Debian (glibc) para disponer de wheels de pydantic-core/uvloop sin compilar.
# uv gestiona el entorno reutilizando pyproject.toml / uv.lock (misma fuente que dev).
# FROM literales (etiqueta + digest) para que Dependabot los actualice.
FROM ghcr.io/astral-sh/uv:0.14.0@sha256:63f073253f2826c7776cfd6072c08003422c4ada0ed87c7edc734ad2358f2c7f AS uv
FROM python:3.12-slim-bookworm@sha256:632b142d1919e68b62ff253ce73cec78dc0ea7ae7809f096f50e36311ac3d0b2

# uv: binario estático desde la imagen oficial (sin pip).
COPY --from=uv /uv /uvx /usr/local/bin/

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PROJECT_ENVIRONMENT=/opt/venv \
    CALIBRATOR_DATA_DIR=/data

WORKDIR /app

# Capa de dependencias cacheable: solo los manifiestos antes que el código.
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev

# Código y contenido de calibración.
COPY app ./app
COPY content ./content

COPY run.sh /run.sh
RUN chmod +x /run.sh

CMD [ "/run.sh" ]
