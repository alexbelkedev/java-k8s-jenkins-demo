FROM jenkins/jenkins:lts-jdk21

USER root
RUN apt-get update && apt-get install -y --no-install-recommends \
      git curl ca-certificates docker.io \
    && rm -rf /var/lib/apt/lists/*

# Install kubectl matching the container's CPU arch (arm64 on M1, amd64 on Intel)
RUN ARCH="$(dpkg --print-architecture)"; \
    case "$ARCH" in \
      arm64|aarch64) KARCH=arm64 ;; \
      amd64|x86_64)  KARCH=amd64 ;; \
      *)             KARCH=amd64 ;; \
    esac; \
    curl -fsSL "https://dl.k8s.io/release/$(curl -fsSL https://dl.k8s.io/release/stable.txt)/bin/linux/${KARCH}/kubectl" -o /usr/local/bin/kubectl && \
    chmod +x /usr/local/bin/kubectl

# Allow Jenkins user to use the Docker CLI (talks to host's docker via mounted socket)
RUN groupadd -f docker && usermod -aG docker jenkins

USER jenkins