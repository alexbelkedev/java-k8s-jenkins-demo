FROM jenkins/jenkins:lts-jdk21

USER root
RUN apt-get update && apt-get install -y --no-install-recommends \
      git curl ca-certificates docker.io \
    && rm -rf /var/lib/apt/lists/*

# Install kubectl (stable)
RUN curl -fsSL https://dl.k8s.io/release/$(curl -fsSL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl -o /usr/local/bin/kubectl \
    && chmod +x /usr/local/bin/kubectl

# Allow Jenkins user to run docker cli (talks to host's docker via mounted socket)
RUN groupadd -for docker && usermod -aG docker jenkins
USER jenkins
