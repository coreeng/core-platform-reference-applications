FROM docker.io/stefanprodan/podinfo:6.17.0

USER 0

# Alpine replaces package revisions in its repositories, so exact pins can break builds.
# Apply available updates from the base image's configured Alpine release repositories.
RUN apk upgrade --no-cache \
 && apk add --no-cache \
      'libcrypto3>=3.5.10-r0' 'libssl3>=3.5.10-r0' 'zlib>=1.4-r0' \
      'busybox>=1.37.0-r32' 'busybox-binsh>=1.37.0-r32' 'ssl_client>=1.37.0-r32'

USER 100:101

EXPOSE 8080

CMD ["./podinfo", "--port=8080"]
