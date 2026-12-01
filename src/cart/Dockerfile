# syntax=docker/dockerfile:1

# ---- Etapa 1: instalar dependencias en un entorno virtual ----
FROM python:3.12.16-slim-bookworm AS build
ENV PIP_NO_CACHE_DIR=1 PIP_DISABLE_PIP_VERSION_CHECK=1
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
# --require-hashes: cada paquete tiene que coincidir con el hash de requirements.txt.
# --only-binary :all:: solo wheels, nunca se ejecuta un setup.py al instalar.
RUN pip install --only-binary :all: --require-hashes -r requirements.txt

# ---- Etapa 2: ejecutar ----
FROM python:3.12.16-slim-bookworm
ENV PATH="/opt/venv/bin:$PATH" PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 \
    CART_PERSISTENCE_PROVIDER=in-memory PORT=8080
# Parches de seguridad de Debian publicados después de la imagen base (Trivy image,
# DEVOPS-33). Ej.: CVE-2025-6020 en libpam (fix 1.5.2-6+deb12u3) salió cuando
# python:3.12.16-slim-bookworm todavía traía deb12u2. Se limpia la caché de apt.
RUN apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && rm -rf /var/lib/apt/lists/*
# Usuario sin privilegios creado para la app
RUN groupadd --system app && useradd --system --gid app --no-create-home app
WORKDIR /app
COPY --from=build /opt/venv /opt/venv
COPY --chown=app:app app ./app
EXPOSE 8080
USER app
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request,sys; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)" || exit 1
CMD ["sh", "-c", "exec uvicorn app.main:app --host 0.0.0.0 --port ${PORT}"]
