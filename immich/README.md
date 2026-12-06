# Immich

English | [简体中文](README.zh.md)

[Immich](https://immich.app/) is a photo and video library with automatic
backup from mobile apps. This stack follows the upstream
[Docker Compose file](https://docs.immich.app/install/docker-compose) and
attaches the containers to the external `traefik-net` network.

| Service | Purpose |
| --- | --- |
| `immich-server` | Web interface and API on port 2283 |
| `immich-machine-learning` | Face recognition and smart search |
| `redis` | Valkey cache and job queue |
| `database` | PostgreSQL with the vector extensions Immich needs |

| Path | Purpose |
| --- | --- |
| `UPLOAD_LOCATION` → `/data` | Photos, videos, thumbnails, and database dumps |
| `DB_DATA_LOCATION` → `/var/lib/postgresql/data` | PostgreSQL data |
| `model-cache` volume | Machine-learning models; downloaded again if lost |

## Usage

1. Copy `.env.example` to `.env`. Set the two locations, a database password
   (upstream recommends only letters and digits), and `IMMICH_VERSION`.

2. Create the external network and start the stack:

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

3. Route the reverse proxy to `immich:2283` and allow large uploads;
   `traefik/dynamic.example/immich.yml` has a Traefik example. Open the site
   and create the administrator account.

## Notes

- All four containers join `traefik-net`, so the database and Valkey are
  reachable from other containers on that network. Use a strong database
  password.
- Hardware-accelerated transcoding and machine learning need the upstream
  `hwaccel.*.yml` files, which are not included here. See the commented
  `extends` sections in `docker-compose.yml`.
- Read the [release notes](https://github.com/immich-app/immich/releases)
  before changing `IMMICH_VERSION`; Immich releases can contain breaking
  changes.
- Back up `UPLOAD_LOCATION`. Immich writes database dumps to its `backups`
  folder by default.
