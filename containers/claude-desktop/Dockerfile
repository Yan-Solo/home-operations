# Claude Desktop (with Claude Code) as a web page: LinuxServer's Selkies base streams the desktop
# to the browser on port 3000. The same idea as alexbelgium's "Claude Desktop" Home Assistant
# add-on, without the Supervisor parts. Built by .github/workflows/claude-desktop.yaml, deployed
# by kubernetes/apps/ai/claude-desktop.
FROM ghcr.io/linuxserver/baseimage-selkies:debiantrixie@sha256:8a46d5b8a7df3424f93f7a9296722d7ba02eb1e79e01a8b3a54fb05c829d2180

# renovate: datasource=github-releases depName=rtk-ai/rtk
ARG RTK_VERSION=v1.4.0
# renovate: datasource=github-releases depName=aovestdipaperino/tokensave
ARG TOKENSAVE_VERSION=v7.19.1
# renovate: datasource=pypi depName=headroom-ai
ARG HEADROOM_VERSION=0.46.0

ENV TITLE="Claude" \
    START_DOCKER="false" \
    SELKIES_AUDIO_ENABLED="false" \
    SELKIES_MICROPHONE_ENABLED="false" \
    SELKIES_GAMEPAD_ENABLED="false" \
    SELKIES_ENABLE_SHARING="false" \
    SELKIES_SECOND_SCREEN="false" \
    SELKIES_USE_BROWSER_CURSORS="true"

# Headroom uploads session summaries to Headroom Labs unless told not to
ENV HEADROOM_BEACON="off" \
    HEADROOM_TELEMETRY="off"

# Claude Desktop and Claude Code from Anthropic's apt repos (always the latest: the image is
# rebuilt weekly). gnome-keyring + dbus-x11 + libsecret: Claude Desktop only keeps its sign-in in a
# Secret Service keyring. Chromium + xdg-utils: the sign-in opens a web page and comes back through
# a claude:// link, which needs a browser inside the streamed desktop.
RUN set -eux; \
    install -d -m 0755 /etc/apt/keyrings; \
    curl -fsSLo /etc/apt/keyrings/claude-desktop.asc https://downloads.claude.ai/claude-desktop/key.asc; \
    curl -fsSLo /etc/apt/keyrings/claude-code.asc https://downloads.claude.ai/keys/claude-code.asc; \
    curl -fsSLo /etc/apt/keyrings/github-cli.gpg https://cli.github.com/packages/githubcli-archive-keyring.gpg; \
    echo "deb [arch=amd64,arm64 signed-by=/etc/apt/keyrings/claude-desktop.asc] https://downloads.claude.ai/claude-desktop/apt/stable stable main" > /etc/apt/sources.list.d/claude-desktop.list; \
    echo "deb [signed-by=/etc/apt/keyrings/claude-code.asc] https://downloads.claude.ai/claude-code/apt/stable stable main" > /etc/apt/sources.list.d/claude-code.list; \
    echo "deb [arch=amd64,arm64 signed-by=/etc/apt/keyrings/github-cli.gpg] https://cli.github.com/packages stable main" > /etc/apt/sources.list.d/github-cli.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        claude-desktop \
        claude-code \
        gnome-keyring \
        dbus-x11 \
        libsecret-1-0 \
        chromium \
        xdg-utils \
        git \
        gh \
        ripgrep \
        jq \
        nodejs \
        python3-venv; \
    test -x /usr/bin/claude; \
    command -v claude-desktop; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

# RTK (compacts command output for Claude Code) and TokenSave (local code graph served over MCP),
# checksum-verified release binaries
RUN set -eux; \
    tmp="$(mktemp -d)"; cd "$tmp"; \
    base="https://github.com/rtk-ai/rtk/releases/download/${RTK_VERSION}"; \
    curl -fsSLO "${base}/rtk-x86_64-unknown-linux-musl.tar.gz"; \
    curl -fsSLO "${base}/checksums.txt"; \
    grep ' rtk-x86_64-unknown-linux-musl.tar.gz$' checksums.txt | sha256sum -c -; \
    mkdir rtk; tar -xzf rtk-x86_64-unknown-linux-musl.tar.gz -C rtk; \
    install -m 0755 "$(find rtk -type f -name rtk | head -n 1)" /usr/local/bin/rtk; \
    base="https://github.com/aovestdipaperino/tokensave/releases/download/${TOKENSAVE_VERSION}"; \
    asset="tokensave-${TOKENSAVE_VERSION}-x86_64-linux.tar.gz"; \
    curl -fsSLO "${base}/${asset}"; \
    curl -fsSLO "${base}/SHA256SUMS"; \
    grep " ${asset}$" SHA256SUMS | sha256sum -c -; \
    mkdir tokensave; tar -xzf "${asset}" -C tokensave; \
    install -m 0755 "$(find tokensave -type f -name tokensave | head -n 1)" /usr/local/bin/tokensave; \
    cd /; rm -rf "$tmp"; \
    rtk --version; tokensave --version

# Headroom (context compression proxy + MCP tools) in its own virtualenv. Only the proxy, code and
# MCP extras: the `ml` extra pulls in PyTorch (~5 GB).
RUN set -eux; \
    /usr/bin/python3 -m venv /opt/headroom; \
    /opt/headroom/bin/pip install --no-cache-dir "headroom-ai[proxy,code,mcp]==${HEADROOM_VERSION}"; \
    ln -s /opt/headroom/bin/headroom /usr/local/bin/headroom; \
    headroom --version

COPY rootfs/ /
