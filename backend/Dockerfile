# syntax=docker/dockerfile:1

FROM python:3.13-slim-bookworm AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    VIRTUAL_ENV=/opt/venv \
    PATH="/opt/venv/bin:$PATH"

WORKDIR /build

RUN python -m venv /opt/venv

COPY requirements.txt .

# Keep every runtime pin, including httpx. Exclude only pytest and pytest-asyncio.
RUN python -c "from pathlib import Path; exclude={'pytest','pytest-asyncio'}; lines=Path('requirements.txt').read_text(encoding='utf-8').splitlines(); kept=[]; \
[kept.append(line) for line in lines if (not line.strip() or line.strip().startswith('#') or line.strip().split('==')[0].split('@')[0].strip().lower() not in exclude)]; \
Path('requirements.runtime.txt').write_text('\\n'.join(kept)+'\\n', encoding='utf-8')"

RUN pip install --no-cache-dir --no-compile --prefer-binary -r requirements.runtime.txt \
    && pip check \
    && apt-get update \
    && apt-get install -y --no-install-recommends binutils \
    && find /opt/venv -type f \( -name '*.cpython-*-linux-gnu.so' -o -name '*.abi3.so' \) ! -path '*/numpy.libs/*' -exec strip --strip-unneeded {} + \
    && find /opt/venv -type d -name '__pycache__' -prune -exec rm -rf {} + \
    && find /opt/venv -type d \( -name tests -o -name test \) -prune -exec rm -rf {} + \
    && find /opt/venv -type f \( -name '*.c' -o -name '*.h' -o -name '*.cpp' -o -name '*.hpp' -o -name '*.pyx' -o -name '*.pxd' -o -name '*.pyi' -o -name '*.a' -o -name '*.exe' \) -delete \
    && chmod -R a+rX /opt/venv \
    && apt-get purge -y binutils \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/*


FROM python:3.13-slim-bookworm AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    VIRTUAL_ENV=/opt/venv \
    PATH="/opt/venv/bin:$PATH" \
    OPENBLAS_NUM_THREADS=1 \
    OMP_NUM_THREADS=1 \
    MKL_NUM_THREADS=1

RUN groupadd --gid 10001 airlock \
    && useradd --uid 10001 --gid 10001 --create-home --home-dir /home/airlock --shell /usr/sbin/nologin airlock \
    && mkdir -p /app \
    && chown airlock:airlock /app /home/airlock \
    && rm -rf \
        /usr/local/include \
        /usr/local/lib/python3.13/ensurepip \
        /usr/local/lib/python3.13/idlelib \
        /usr/local/lib/python3.13/tkinter \
        /usr/local/lib/python3.13/turtledemo \
        /usr/local/lib/python3.13/pydoc_data \
        /usr/local/lib/python3.13/site-packages/pip \
        /usr/local/lib/python3.13/site-packages/pip-*.dist-info \
        /usr/local/bin/pip \
        /usr/local/bin/pip3 \
        /usr/local/bin/pip3.13 \
        /usr/local/bin/idle \
        /usr/local/bin/idle3 \
        /usr/local/bin/idle3.13 \
        /usr/local/bin/pydoc \
        /usr/local/bin/pydoc3 \
        /usr/local/bin/pydoc3.13 \
        /usr/local/lib/python3.13/lib-dynload/_tkinter*.so \
        /usr/share/man \
        /usr/local/man \
        /usr/local/share/man \
        /var/cache/apt \
        /var/cache/debconf \
        /var/log \
        /root/.cache \
    && mkdir -p /var/log /var/cache

COPY --from=builder --chown=airlock:airlock /opt/venv /opt/venv

WORKDIR /app

COPY --chown=airlock:airlock app/ ./app/


# Flatten the cleaned runtime filesystem so deleted base-image files are not retained in lower layers.
FROM scratch

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    VIRTUAL_ENV=/opt/venv \
    PATH="/opt/venv/bin:/usr/local/bin:/usr/local/sbin:/usr/sbin:/usr/bin:/sbin:/bin" \
    OPENBLAS_NUM_THREADS=1 \
    OMP_NUM_THREADS=1 \
    MKL_NUM_THREADS=1 \
    LANG=C.UTF-8 \
    TLDEXTRACT_CACHE="" \
    TLDEXTRACT_PUBLIC_SUFFIX_LIST_URLS=""

# Public suffix classification must operate locally without cold-start downloads.
COPY --from=runtime / /

WORKDIR /app

USER 10001:10001

# Phase 3 will replace this with the real Uvicorn startup command after app/main.py exists.
CMD ["python", "-m", "pip", "check"]
