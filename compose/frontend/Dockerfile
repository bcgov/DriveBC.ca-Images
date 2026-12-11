FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

RUN addgroup -S nonroot \
    && adduser -S nonroot -G nonroot

EXPOSE 8080

RUN apk add --no-cache \
    caddy \
    bash \
    curl

COPY --chmod=755 ./compose/frontend/Caddyfile /Caddyfile

USER nonroot

CMD ["caddy", "run", "--config", "/Caddyfile"]