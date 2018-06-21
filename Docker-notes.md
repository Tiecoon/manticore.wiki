```
docker pull trailofbits/manticore
OR
docker build -t manticore . # from tree root, build container from Dockerfile





docker run -it -v `pwd`/examples:/home/manticore/examples manticore 
docker rm (docker ps -a -q) # delete all containers
docker images # view images
```