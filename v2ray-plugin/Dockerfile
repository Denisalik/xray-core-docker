# syntax=docker/dockerfile:latest
FROM ghcr.io/xtls/xray-core:26.11.10 AS build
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

RUN apt-get update \
    && apt-get install -y --no-install-recommends wget ca-certificates \
    && wget -q https://github.com/shadowsocks/v2ray-plugin/releases/download/v1.3.2/v2ray-plugin-linux-amd64-v1.3.2.tar.gz \
    && tar -xzf v2ray-plugin-linux-amd64-v1.3.2.tar.gz \
    && mv v2ray-plugin_linux_amd64 /usr/local/bin/v2ray-plugin \
    && chmod +x /usr/local/bin/v2ray-plugin \
    && rm -f v2ray-plugin-linux-amd64-v1.3.2.tar.gz

ENTRYPOINT [ "/usr/local/bin/xray" ]
CMD [ "-confdir", "/usr/local/etc/xray/" ]