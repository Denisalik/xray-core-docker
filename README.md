# Xray-core Dockerfile
Because original official image uses `gcr.io/distroless/static:nonroot` it is hard to modify it, so this image is building `xray-core` in `ubuntu:22.04` image.
## Build
```shell
#build and run
docker build -t <username>/<reponame>:<tag>
docker run -d -p <host_port>:<container_port> <username>/<reponame>:<tag>
#push into repository
docker login
docker push <username>/<reponame>:<tag>
```
## Github workflow builds all images according to the version of xray-core
Use release with tag to build image