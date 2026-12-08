FROM kalilinux/kali-rolling

ENV DEBIAN_FRONTEND=noninteractive
ENV TERM=xterm-256color
ENV PATH="/opt/lab/bin:${PATH}"

LABEL org.opencontainers.image.title="Kali Rolling Windows Lab" \
      org.opencontainers.image.description="Kali dev container with QEMU Windows Server lab and DinD tooling" \
      org.opencontainers.image.licenses="GPL-3.0-or-later"

RUN apt-get update && apt-get install -y --no-install-recommends \
    kali-linux-headless \
    docker-compose docker-buildx \
    git git-lfs curl wget ca-certificates tar openssl \
    nodejs npm \
    openssh-client jq nano vim sudo \
    iproute2 iputils-ping net-tools dnsutils \
    python3 python3-pip python3-venv \
    qemu-system-x86 qemu-utils ovmf \
    novnc websockify \
    procps psmisc file socat \
    bash-completion \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Docker CLI (DinD client), arch-aware
RUN ARCH="$(uname -m)" \
    && curl -fsSL "https://download.docker.com/linux/static/stable/${ARCH}/docker-28.5.2.tgz" -o /tmp/docker.tgz \
    && tar -xzf /tmp/docker.tgz -C /tmp \
    && install -m 0755 /tmp/docker/docker /usr/local/bin/docker \
    && rm -rf /tmp/docker /tmp/docker.tgz \
    && docker --version

RUN mkdir -p /vmdata /opt/lab
WORKDIR /workspace

HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
    CMD bash -c 'command -v qemu-system-x86_64 >/dev/null && command -v websockify >/dev/null' || exit 1

CMD ["sleep", "infinity"]
