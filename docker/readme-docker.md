# Docker

## Gestion des images
```
docker image ls
docker pull postgres:18
```

## Créer un conteneur
```
docker run --name pgdbsport -e POSTGRES_PASSWORD=mysecretpassword -d postgres:18
docker ps 
docker ps -a            # active and inactive
docker logs pgdbsport
```

## Executer dans un conteneur
```
docker exec -it pgdbsport bash
docker exec -it pgdbsport psql -U postgres
```

Conteneur provisoire (--rm):
```
docker run --rm -it python:3.14   # commande par défaut: python
```

## Cycle de vie
```
docker stop pgdbsport
docker start pgdbsport

docker stop pgdbsport
docker rm pgdbsport
```

## Demo API + DB + ADMIN
En CLI:
```
docker run --name pgdbsport -e POSTGRES_PASSWORD=mysecretpassword -p 5433:5432 -d postgres:18
```

Avec docker compose (fichier docker-compose.yml + .env):

### Lancement
```
cd movie
docker compose up -d
```

### Image personnalisée
Utilise un fichier Dockerfile:
```
cd pythonapi
docker build -t movieapi:0.1 .
```


Et après ajout dans le docker-compose.yml du service api basé sur cette image:
```
cd movie
docker compose up -d api
```

### Arret/Suppression
```
docker compose down api
docker compose down
```

### Rejoindre un réseau existant
```
docker run -it --name rockylinux --network movie_default rockylinux:9
```
