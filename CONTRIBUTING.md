# developing environment

## prerequisites

- Docker
- Docker Compose

```sh
# create .env file
cp .env.example .env

# build (option `--no-cache`)
docker compose build

# up (option `--build`)
docker compose up -d

# down
docker compose down
```

## proxy

http://localhost:8080

## application

http://app.localhost:8080

## smtp

http://smtp.localhost:8080

# CI

using `carthage-software/mago`

```sh
# format
docker compose exec application composer format

# lint
docker compose exec application composer lint

# analyze
docker compose exec application composer analyze
```

# icons

Tempest icons uses iconify.
This project ues `material-symbols`.

```
<x-icon name="material-symbols:"/>
```

search icons https://icon-sets.iconify.design/material-symbols/
