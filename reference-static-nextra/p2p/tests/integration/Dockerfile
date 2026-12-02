FROM docker.io/alpine:3.24.4

RUN apk upgrade --no-cache \
 && apk add --no-cache \
      'libcrypto3>=3.5.10-r0' 'libssl3>=3.5.10-r0' 'zlib>=1.4-r0' \
      'busybox>=1.37.0-r32' 'busybox-binsh>=1.37.0-r32' 'ssl_client>=1.37.0-r32'

ENTRYPOINT ["echo"]
CMD ["### integration tests not implemented ###"]
