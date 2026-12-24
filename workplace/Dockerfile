FROM debian:trixie-slim
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl git ripgrep less procps \
 && rm -rf /var/lib/apt/lists/*
RUN useradd -m -s /bin/bash dev && mkdir -p /workspace /home/dev/.claude && chown dev:dev /workspace /home/dev/.claude
USER dev
RUN curl -fsSL https://claude.ai/install.sh | bash
ENV PATH=/home/dev/.local/bin:$PATH \
    CLAUDE_CONFIG_DIR=/home/dev/.claude \
    DISABLE_AUTOUPDATER=1
WORKDIR /workspace
CMD ["sleep", "infinity"]
