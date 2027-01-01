FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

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