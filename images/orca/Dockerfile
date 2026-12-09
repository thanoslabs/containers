# syntax=docker/dockerfile:1
FROM node:24.22.2-bookworm-slim@sha256:c86ecead9e55a5210ac1727de38a4ca840bf03dcaf34dc9749addbf383b1920c
ARG ORCA_VERSION=1.4.302
ARG TARGETARCH
ARG MISE_VERSION=v2026.10.10
ARG CODEX_VERSION=0.163.0
ARG PI_VERSION=1.4.0

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl git python3 python3-venv python3-pip \
    build-essential pkg-config ripgrep unzip xz-utils \
    && rm -rf /var/lib/apt/lists/*

# Bundle agents at build time instead of installing them on the live PVC.
RUN npm install --global --no-fund --no-audit \
    "@openai/codex@${CODEX_VERSION}" \
    "@earendil-works/pi-coding-agent@${PI_VERSION}"

RUN set -eux; \
    case "${TARGETARCH}" in \
      amd64) arch=linux-x64 ;; \
      arm64) arch=linux-arm64 ;; \
      *) echo "unsupported architecture: ${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    curl -fsSL "https://github.com/jdx/mise/releases/download/${MISE_VERSION}/mise-${MISE_VERSION}-${arch}.tar.xz" -o /tmp/mise.tar.xz; \
    mkdir -p /tmp/mise-unpack; \
    tar -xJf /tmp/mise.tar.xz -C /tmp/mise-unpack; \
    mise_bin="$(find /tmp/mise-unpack -type f -name mise -print -quit)"; \
    test -n "$mise_bin"; \
    install -m 0755 "$mise_bin" /usr/local/bin/mise; \
    rm -rf /tmp/mise.tar.xz /tmp/mise-unpack

ENV PATH=/opt/mise/shims:/usr/local/bin:/usr/bin:/bin
COPY mise.toml /etc/mise/config.toml
RUN mkdir -p /opt/mise /tmp/mise-cache /tmp/mise-state \
    && cd /etc/mise \
    && MISE_DATA_DIR=/opt/mise MISE_CACHE_DIR=/tmp/mise-cache MISE_STATE_DIR=/tmp/mise-state mise trust \
    && MISE_DATA_DIR=/opt/mise MISE_CACHE_DIR=/tmp/mise-cache MISE_STATE_DIR=/tmp/mise-state mise install \
    && MISE_DATA_DIR=/opt/mise MISE_CACHE_DIR=/tmp/mise-cache MISE_STATE_DIR=/tmp/mise-state mise reshim \
    && rm -rf /tmp/mise-cache /tmp/mise-state


RUN set -eux; \
    case "${TARGETARCH}" in \
      amd64) arch=x64; sha=5ce9aaaf650da9d9fc62866b416111bf650348a563ab8cd1aa3321409e2c9ddf ;; \
      arm64) arch=arm64; sha=77a2f26b524f888791c8d1b0b086d03d9978649737ef70b7d217ed0a061d8fcc ;; \
      *) exit 1 ;; \
    esac; \
    curl -fsSL "https://github.com/stablyai/orca/releases/download/v${ORCA_VERSION}/orca-server-linux-${arch}.tar.gz" -o /tmp/orca.tar.gz; \
    echo "$sha  /tmp/orca.tar.gz" | sha256sum -c -; \
    mkdir -p /opt/orca-server; \
    tar -xzf /tmp/orca.tar.gz -C /opt/orca-server --strip-components=1; \
    rm /tmp/orca.tar.gz; \
    /opt/orca-server/bin/orca-ide --help >/dev/null; \
    mkdir -p /workspace; chown 1000:1000 /workspace
ENV HOME=/home/node PATH=/opt/orca-server/bin:/opt/mise/shims:/usr/local/bin:/usr/bin:/bin
USER 1000:1000
WORKDIR /workspace
EXPOSE 6768
ENTRYPOINT ["orca-ide"]
CMD ["serve", "--bind", "0.0.0.0", "--port", "6768", "--no-pairing", "--refuse-public"]
