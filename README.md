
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

## Plus - Pagina dinamica

La versione v2 include un modulo di login realizzato
con HTML, CSS e JavaScript.

Il modulo visualizza un messaggio di benvenuto
personalizzato e simula l'autenticazione dell'utente.

### Build della versione v2

```bash
docker build -t mio-webserver:v2 .
```

### Avvio del container

```bash
docker run -d --name mio-container -p 127.0.0.1:8080:80 mio-webserver:v2
```

La pagina è accessibile all'indirizzo:
http://localhost:8080

Nota: se esiste già un container con lo stesso nome,
è necessario arrestarlo e rimuoverlo prima dell'avvio.
