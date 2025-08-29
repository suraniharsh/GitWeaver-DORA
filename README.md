# GitWeaver

## Setup with Docker

```bash
docker volume create gitweaver_postgres_data
docker volume create gitweaver_keys

docker run --name gitweaver \
  -p 3333:3333 \
  -p 9696:9696 \
  -p 9697:9697 \
  -v gitweaver_postgres_data:/var/lib/postgresql/data \
  -v gitweaver_keys:/app/keys \
  -d gitweavereng/gitweaver:latest

docker logs -f gitweaver
````

App: [http://localhost:3333](http://localhost:3333)

## Update / Restart

```bash
docker pull gitweavereng/gitweaver:latest
docker rm -f gitweaver || true
docker run --name gitweaver \
  -p 3333:3333 \
  -v gitweaver_postgres_data:/var/lib/postgresql/data \
  -v gitweaver_keys:/app/keys \
  -d gitweavereng/gitweaver:latest
docker logs -f gitweaver
```

## Stop

```bash
docker stop gitweaver
```

## Remove Data

```bash
docker volume rm gitweaver_postgres_data gitweaver_keys
```
