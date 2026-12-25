# syntax=docker/dockerfile:latest
FROM ghcr.io/jolymmiles/xray-core:26.11.10-1249 AS build
# Build final image
FROM ubuntu:22.04

COPY --from=build --chown=0:0 --chmod=755 /usr/local/bin/xray /usr/local/bin/xray
COPY --from=build --chown=65532:65532 --chmod=755 /usr/local/share/xray /usr/local/share/xray
COPY --from=build --chown=65532:65532 --chmod=644 /usr/local/share/xray/*.dat /usr/local/share/xray/
COPY --from=build --chown=0:65532 --chmod=750 /usr/local/etc/xray /usr/local/etc/xray
COPY --from=build --chown=0:65532 --chmod=640 /usr/local/etc/xray/*.json /usr/local/etc/xray/
COPY --from=build --chown=65532:65532 --chmod=700 /var/log/xray /var/log/xray

VOLUME /usr/local/etc/xray
VOLUME /var/log/xray

ARG TZ=Etc/UTC
ENV TZ=$TZ

ENTRYPOINT [ "/usr/local/bin/xray" ]
CMD [ "-confdir", "/usr/local/etc/xray/" ]