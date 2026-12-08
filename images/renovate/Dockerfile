ARG RENOVATE_VERSION

FROM ghcr.io/renovatebot/renovate:${RENOVATE_VERSION}

COPY rootfs/ /

USER root
WORKDIR /usr/local/renovate

RUN git apply --verbose patches/*.patch

USER ubuntu
WORKDIR /usr/src/app
