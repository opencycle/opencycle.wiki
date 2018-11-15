We maintain an Opencycle Docker image on Docker Hub.
```bash
$ docker container run opencycle/opencycle:latest
```
It is based on the php:7.2-fpm-alpine image and exposes PHP-FPM on port 9000. You will need to link a web server and a database. An example docker-compose.yml is provided.

```bash
$ curl -sSL https://raw.githubusercontent.com/opencycle/opencycle/master/docker-compose.yml > docker-compose.yml
$ docker-compose up -d
```