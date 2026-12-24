FROM jenkins/jenkins:2.541.3-lts-jdk17
USER root
# Install essential tools: Docker CLI, kubectl, kustomize
# Note: trivy and conftest run as Docker containers in the pipeline
RUN apt-get update && apt-get install -y --no-install-recommends \
    docker-cli \
    curl \
    jq \
    python3 \
    python3-venv \
    make \
    wget \
 && rm -rf /var/lib/apt/lists/*

# Install kubectl
RUN curl -fsSLo /usr/local/bin/kubectl https://dl.k8s.io/release/v1.31.4/bin/linux/amd64/kubectl \
 && chmod +x /usr/local/bin/kubectl

# Install kustomize (direct download)
RUN curl -fsSL https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv5.5.0/kustomize_v5.5.0_linux_amd64.tar.gz \
    -o /tmp/kustomize.tar.gz \
 && tar xzf /tmp/kustomize.tar.gz -C /usr/local/bin \
 && chmod +x /usr/local/bin/kustomize \
 && rm /tmp/kustomize.tar.gz
# Install docker compose v2 plugin (the pipeline runs `docker compose`)
RUN mkdir -p /usr/local/lib/docker/cli-plugins \
 && curl -fsSL https://github.com/docker/compose/releases/download/v2.32.1/docker-compose-linux-x86_64 \
    -o /usr/local/lib/docker/cli-plugins/docker-compose \
 && chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt
COPY casc.yaml /usr/share/jenkins/casc.yaml
