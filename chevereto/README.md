# Chevereto-Free

English | [简体中文](README.zh.md)

[Chevereto-Free](https://github.com/rodber/chevereto-free) is a self-hosted
image hosting service. This stack runs the Chevereto-Free application with a
MariaDB database.

| Path | Purpose |
| --- | --- |
| `APP_DIR/images` → `/var/www/html/images` | Uploaded images |
| `APP_DIR/content` → `/var/www/html/content` | Site content and assets |
| `DATABASE_DIR/database` → `/var/lib/mysql` | MariaDB data |

## Usage

1. Copy `.env.example` to `.env` and set the two directories, `TZ`, and the
   passwords. `CHEVERETO_DB_USER`, `CHEVERETO_DB_PASS`, and
   `CHEVERETO_DB_NAME` must match `MYSQL_USER`, `MYSQL_PASSWORD`, and
   `MYSQL_DATABASE`. Keep `CHEVERETO_DB_HOST=database`, the name of the
   database service, and `CHEVERETO_DB_PORT=3306`, the port MariaDB listens
   on.

2. Create the external network and start the stack:

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

3. Route the reverse proxy to `chevereto-free_app:80`;
   `traefik/dynamic.example/chevereto.yml` has a Traefik example. Open the
   site and follow the installer to create the administrator account.

## Notes

- `CHEVERETO_HTTPS=0` because TLS ends at the reverse proxy.
- The built-in updater is disabled. Update by changing the image tag.
- The database container is excluded from WUD update notices
  (`wud.watch=false`).
- For a backup, stop both containers and copy `APP_DIR` and `DATABASE_DIR`,
  or dump the database with `mysqldump` while it is running.

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Use Chevereto-free to Build a Private Image Bed](https://blog.jinli.io/en/p/use-chevereto-free-to-build-a-private-image-bed/) ([中文](https://blog.jinli.io/p/使用chevereto-free搭建私人图床/))
