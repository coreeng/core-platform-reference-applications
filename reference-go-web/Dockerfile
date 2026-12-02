FROM docker.io/golang:1.27.4-alpine3.24 AS build
WORKDIR /app
COPY ./cmd /app/cmd
COPY go.mod /app
COPY go.sum /app

RUN go build -o service /app/cmd/service/main.go

FROM docker.io/alpine:3.24.4

RUN apk upgrade --no-cache \
 && apk add --no-cache \
      'libcrypto3>=3.5.10-r0' 'libssl3>=3.5.10-r0' 'zlib>=1.4-r0' \
      'busybox>=1.37.0-r32' 'busybox-binsh>=1.37.0-r32' 'ssl_client>=1.37.0-r32'

WORKDIR /app
COPY --from=build /app/service ./

CMD ["./service"]

EXPOSE 8080 8081
