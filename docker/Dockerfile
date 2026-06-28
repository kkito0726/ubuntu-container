# syntax=docker/dockerfile:1
# Python / Go / Node を備えたサンドボックス用 Ubuntu コンテナ
FROM ubuntu:24.04

# ---- バージョン定義（ここを書き換えれば更新できる） ----
ARG PYTHON_VERSION=3.12.11
ARG GO_VERSION=1.26.4
# Go 公式チェックサム（https://go.dev/dl/?mode=json で取得。GO_VERSION 更新時は必ず差し替える）
ARG GO_SHA256_amd64=1153d3d50e0ac764b447adfe05c2bcf08e889d42a02e0fe0259bd47f6733ad7f
ARG GO_SHA256_arm64=ef758ae7c6cf9267c9c0ef080b8965f453d89ab2d25d9eb22de4405925238768
ARG NODE_MAJOR=24
# npm はビルド再現性のためバージョン固定（@latest は使わない）
ARG NPM_VERSION=11.17.0
# buildx が自動で渡す（amd64 / arm64）
ARG TARGETARCH

LABEL org.opencontainers.image.title="dev-sandbox" \
      org.opencontainers.image.description="Ubuntu sandbox with Python, Go and Node" \
      org.opencontainers.image.source="local"

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

# ubuntu イメージ既定の apt キャッシュ自動削除を無効化（キャッシュマウントを効かせるため）
RUN rm -f /etc/apt/apt.conf.d/docker-clean \
    && echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache

# ---- 共通ツール & 各言語のビルド依存（サンドボックスなのでコンパイラは残す） ----
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl wget git xz-utils sudo locales \
    build-essential pkg-config \
    libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev \
    libncursesw5-dev libffi-dev liblzma-dev tk-dev uuid-dev \
    && locale-gen C.UTF-8

# ---- Python (指定パッチ版をソースからビルド) ----
RUN set -eux; \
    cd /tmp; \
    curl -fsSLO "https://www.python.org/ftp/python/${PYTHON_VERSION}/Python-${PYTHON_VERSION}.tar.xz"; \
    tar -xf "Python-${PYTHON_VERSION}.tar.xz"; \
    cd "Python-${PYTHON_VERSION}"; \
    ./configure --enable-optimizations --with-ensurepip=install; \
    make -j "$(nproc)"; \
    make altinstall; \
    cd /; rm -rf /tmp/Python-*; \
    ln -sf /usr/local/bin/python3.12 /usr/local/bin/python3; \
    ln -sf /usr/local/bin/python3.12 /usr/local/bin/python; \
    ln -sf /usr/local/bin/pip3.12 /usr/local/bin/pip3; \
    ln -sf /usr/local/bin/pip3.12 /usr/local/bin/pip; \
    python3 -m pip install --no-cache-dir --upgrade pip

# ---- Go (公式バイナリ + SHA256 検証。不一致・未対応 arch は必ず失敗させる) ----
RUN set -eux; \
    case "${TARGETARCH}" in \
      amd64) GOARCH=amd64; GO_SHA256="${GO_SHA256_amd64}" ;; \
      arm64) GOARCH=arm64; GO_SHA256="${GO_SHA256_arm64}" ;; \
      *) echo "unsupported TARGETARCH: ${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    url="https://go.dev/dl/go${GO_VERSION}.linux-${GOARCH}.tar.gz"; \
    curl -fsSL "$url" -o /tmp/go.tar.gz; \
    echo "${GO_SHA256}  /tmp/go.tar.gz" | sha256sum -c -; \
    tar -C /usr/local -xzf /tmp/go.tar.gz; \
    rm -f /tmp/go.tar.gz

# ---- Node.js (NodeSource の安定版) ----
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    set -eux; \
    curl -fsSL "https://deb.nodesource.com/setup_${NODE_MAJOR}.x" | bash -; \
    apt-get install -y --no-install-recommends nodejs; \
    npm install -g "npm@${NPM_VERSION}"

# ---- GitHub CLI (gh) 公式 apt リポジトリ ----
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    set -eux; \
    install -d -m 0755 /etc/apt/keyrings; \
    keyring=/etc/apt/keyrings/githubcli-archive-keyring.gpg; \
    wget -nv -O "$keyring" https://cli.github.com/packages/githubcli-archive-keyring.gpg; \
    chmod go+r "$keyring"; \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=${keyring}] https://cli.github.com/packages stable main" \
      > /etc/apt/sources.list.d/github-cli.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends gh

# ---- 非 root ユーザ（既定 ubuntu ユーザを置き換え、passwordless sudo を付与） ----
RUN set -eux; \
    userdel -r ubuntu 2>/dev/null || true; \
    useradd -m -s /bin/bash -u 1000 dev; \
    echo 'dev ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/dev; \
    chmod 0440 /etc/sudoers.d/dev; \
    install -d -o dev -g dev /workspace

ENV HOME=/home/dev \
    GOPATH=/home/dev/go \
    PATH=/home/dev/.local/bin:/usr/local/go/bin:/home/dev/go/bin:/usr/local/bin:/usr/bin:/bin

USER dev
WORKDIR /workspace

# ---- Claude Code (公式インストーラ。dev ユーザの ~/.local/bin に入る) ----
RUN set -eux; \
    curl -fsSL https://claude.ai/install.sh | bash; \
    claude --version

# ---- gopls (Go language server: 定義ジャンプ・補完用。GOPATH/bin に入る) ----
RUN set -eux; \
    go install golang.org/x/tools/gopls@v0.22.0; \
    gopls version

CMD ["/bin/bash"]
