FROM alpine:3.25.0

RUN apk add --no-cache gettext-envsubst

COPY rootfs/ /

WORKDIR /workdir

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
