# Tauri DevContainer 用 Dockerfile（Node.js + 非root + Windowsクロスビルド対応）
FROM mcr.microsoft.com/devcontainers/base:debian

# 環境変数
ENV LANG=C.UTF-8
ENV CARGO_HOME=/home/vscode/.cargo
ENV PATH="${CARGO_HOME}/bin:${PATH}"
ENV PKG_CONFIG_PATH=/usr/lib/x86_64-linux-gnu/pkgconfig
ENV CARGO_TARGET_DIR=/workspace/target

# 必須パッケージ（Node.js含む）をインストール
RUN apt-get update && apt-get install -y \
    curl \
    ca-certificates \
    build-essential \
    libssl-dev \
    pkg-config \
    libgtk-3-dev \
    libwebkit2gtk-4.1-dev \
    librsvg2-dev \
    libsoup-3.0-dev \
    libglib2.0-dev \
    libcairo2-dev \
    libpango1.0-dev \
    libgdk-pixbuf2.0-dev \
    xz-utils \
    wget \
    git \
    wine \
    nsis \
    mingw-w64 \
    lld \
    llvm && \
    # Node.js 18 (LTS) をインストール
    curl -fsSL https://deb.nodesource.com/setup_18.x | bash - && \
    apt-get install -y nodejs && \
    node -v && npm -v && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# ユーザーを vscode に切り替えて Rust をインストール
USER vscode
WORKDIR /home/vscode

RUN curl https://sh.rustup.rs -sSf | sh -s -- -y && \
    . "${CARGO_HOME}/env" && \
    rustup default stable && \
    rustup target add x86_64-pc-windows-gnu

# プロジェクトの作業ディレクトリへ
WORKDIR /workspace
