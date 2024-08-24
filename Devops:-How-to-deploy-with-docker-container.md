## Running Instructions
1. install the community edition of docker engine [source](https://docs.docker.com/engine/install/)
1. build the docker image `docker build -t kartevomorgen .`
1. get the image id from docker `docker images`
1. run a container with that image `docker run -d  -p 3000:3000/tcp <image id>`

## Verification instructions
1. get the container id `docker ps`
   1. if nothing is shown then the container is not running
   1. all containers including the stopped ones can be listed via `docker ps -a`
1. read the docker logs `docker logs -n 200 -f <container id>`

## Gotchas
- the docker file builds and runs in the production mode. it means no hot-reloading is available
- the exposed port is `3000`
- tag-synchronizer is not yet available via docker

## File directory
the docker file is placed [here](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/Dockerfile)