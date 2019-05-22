**REFERENCES**

https://docs.docker.com/compose/production/

**DOCKER COMPOSE**

```
docker-compose build
docker-compose up     # bring up
docker-compose up -d      # bring up in background (detatched)
docker-compose ps      # see what is currently running
docker-compose stop      # stop your services once
docker-compose down --volumes      # bring everything down, removing the containers entirely, with the down command. Pass --volumes to also remove the data volume
docker-compose logs     # can also do tail -f, head, tail and so on
docker-compose run web env      # see what environment variables are available to the web service
```

**DOCKER**

IMAGES

```
docker images     # list all images
docker image ls -a     # List all images on this machine
docker image rm <image id>     # Remove specified image from this machine
docker image rm $(docker image ls -a -q)     # Remove all images from this machine
docker login     # Log in this CLI session using your Docker credentials
docker tag <image> username/repository:tag  # Tag <image> for upload to registry
docker push username/repository:tag     # Upload tagged image to registry
docker run username/repository:tag     # Run image from a registry
```

CONTAINERS

```
docker ps -a     # list all containers
docker container ls     # List all running containers
docker container ls -a     # List all containers, even those not running
docker container stop <hash>     # Gracefully stop the specified container
docker container kill <hash>     # Force shutdown of the specified container
docker container rm <hash>     # Remove specified container from this machine
docker container rm $(docker container ls -a -q)     # Remove all containers

docker system prune     # delete dangling resources
docker system prune -a     # delete all (I think)
```

BASH

```
docker exec -it CONTAINER_ID bash     # interactive bash session on containers
```

COPY / EDIT FILES

```
docker cp <container>:/path/to/file.ext .
docker cp file.ext <container>:/path/to/file.ext
```

BUILD

```
docker build -t lovelytag .  # Create image using this directory's Dockerfile
```

RUN

```
docker run -p 4000:80 lovelytag  # Run "lovelytag" mapping port 4000 to 80
docker run -d -p 4000:80 lovelytag     # Same thing, but in detached mode
```


