
# Esercitazione Docker - Lezione 5

## Descrizione
Deploy locale di un webserver Nginx utilizzando Docker.

## Tecnologie utilizzate
- Docker
- Nginx (nginx:alpine)
- HTML

## Build dell'immagine

```bash
docker build -t mio-webserver .
```

## Tag dell'immagine

```bash
docker tag mio-webserver:latest mio-webserver:v1
```

## Avvio del container

```bash
docker run -d --name mio-container -p 127.0.0.1:8080:80 mio-webserver:v1
```

## Accesso al webserver

http://localhost:8080

## Comandi Docker CLI testati

- docker run
- docker ps
- docker ps -a
- docker build
- docker pull
- docker images
- docker exec
- docker logs
- docker stop
- docker start
- docker kill
- docker rm
- docker container prune
- docker inspect
- docker volume create
- docker volume ls
- docker volume inspect
- docker volume rm
- docker tag
