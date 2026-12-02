ARG OPENTOFU_VERSION=1.13.11
ARG TERRAGRUNT_VERSION=1.2.3
ARG JQ_VERSION=1.8.2

FROM docker.io/debian:trixie@sha256:3cda3ca472ce45507a5109c6a3907093e24d9ae67d55954c9a07a45665dafba2 AS tooling

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

WORKDIR /tmp

ARG OPENTOFU_VERSION
ARG TERRAGRUNT_VERSION
ARG JQ_VERSION

# Install dependencies
# hadolint ignore=DL3008
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
 apt-get update \
 && apt-get upgrade -y \
 && apt-get install --no-install-recommends -y \
  ca-certificates \
  curl \
  git \
  make \
  vim-tiny \
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/* /usr/share/doc/* \
 && rm -f /var/lib/dpkg/info/*.md5sums

# Install jq
RUN curl -Lsfo jq "https://github.com/jqlang/jq/releases/download/jq-${JQ_VERSION}/jq-linux-$(dpkg --print-architecture)" \
 && install -o root -g root -m 0755 jq /usr/local/bin/jq \
 && rm jq \
 && jq --version

# Install opentofu
RUN curl -Lsfo opentofu.tgz "https://github.com/opentofu/opentofu/releases/download/v${OPENTOFU_VERSION}/tofu_${OPENTOFU_VERSION}_linux_$(uname -m | sed -e "s/aarch64/arm64/" -e "s/x86_64/amd64/").tar.gz" \
 && tar zxf opentofu.tgz tofu \
 && install -o root -g root -m 0755 tofu /usr/local/bin/ \
 && rm opentofu.tgz tofu \
 && tofu version

# Install terragrunt
RUN curl -Lsfo terragrunt "https://github.com/gruntwork-io/terragrunt/releases/download/v${TERRAGRUNT_VERSION}/terragrunt_linux_$(uname -m | sed -e "s/aarch64/arm64/" -e "s/x86_64/amd64/")" \
 && install -o root -g root -m 0755 terragrunt /usr/local/bin/ \
 && rm terragrunt \
 && terragrunt -version

# Install yq
ARG YQ_VERSION=4.54.3
RUN curl -Lso yq "https://github.com/mikefarah/yq/releases/download/v${YQ_VERSION}/yq_linux_$(uname -m | sed -e "s/aarch64/arm64/" -e "s/x86_64/amd64/")" \
 && install -o root -g root -m 0755 yq /usr/local/bin/ \
 && rm yq \
 && yq --version

FROM tooling AS lint

WORKDIR /app

# Copy infrastructure
COPY infrastructure/ ./

# Check tf & tg formatting
RUN tofu fmt -check -diff -recursive && \
    terragrunt hcl fmt --check && \
    P2P_VERSION=lint environment=lint tenant_name=lint app_name=lint terragrunt hcl validate

FROM lint

# Cache terraform providers, and persist cache in the image
RUN --mount=type=cache,target=/var/tmp/terraform \
 TF_PLUGIN_CACHE_DIR=/var/tmp/terraform \
 TF_PLUGIN_CACHE_DESTINATION=/var/cache/terraform \
 make infra-init-cache
ENV TF_PLUGIN_CACHE_DIR=/var/cache/terraform

ENV CHECKPOINT_DISABLE=true

# Set version
ARG P2P_VERSION
ENV P2P_VERSION=${P2P_VERSION}
