# Xray-core Dockerfile
Because original official image uses `gcr.io/distroless/static:nonroot` it is hard to modify it, so this image is building `xray-core` in `ubuntu:22.04` image.

Github workflow builds all images according to the version of xray-core.
## Usage
Dockerfile:
```Dockerfile
FROM ghcr.io/denisalik/xray-core-docker:26.11.10 AS base
```
docker-compose.yml:
```yaml
services:
  xray:
    image: ghcr.io/denisalik/xray-core-docker:26.11.10
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./config.json:/usr/local/etc/xray/config.json
      - ./logs:/var/log/xray
```
## Create Release
Go to your repo → Releases → Draft a new release.

Choose or create a tag (e.g., v1.2.3). The tag name becomes the Docker image tag (a leading v is stripped, so v1.2.3 → 1.2.3).

Check "Set as a pre-release" if it's a prerelease.

Click Publish release.
## Build
```shell
#build and run
docker build -t <username>/<reponame>:<tag>
docker run -d -p <host_port>:<container_port> <username>/<reponame>:<tag>
#push into repository
docker login
docker push <username>/<reponame>:<tag>
```
## V2ray-plugin
Image with V2ray-plugin is `ghcr.io/denisalik/xray-core-docker:<tag>-v2ray`.

## Fork Fix
Official image doesn't support all features, this fork is fixed some of them, look at `Fork features` to see all fixes. Set `fork-fix` to true to set it.

Fork: `https://github.com/Jolymmiles/Xray-core`

Image with fix is `ghcr.io/denisalik/xray-core-docker:<tag>-fix`.