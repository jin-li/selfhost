# Nextcloud

English | [简体中文](README.zh.md)

[Nextcloud](https://nextcloud.com/) provides file sync and sharing, calendars,
contacts, and other collaboration apps. This stack uses the official
`nextcloud` Apache image with MariaDB.

| Service | Purpose |
| --- | --- |
| `mariadb` | Database |
| `app` | Nextcloud with Apache on port 80 |
| `cron` | Runs Nextcloud background jobs every 5 minutes |

| Path | Purpose |
| --- | --- |
| `APP_DIR/app` → `/var/www/html` | Application, `config/`, apps, themes, and user files in `data/` |
| `DATABASE_DIR/db` → `/var/lib/mysql` | MariaDB data |

## Usage

1. Copy `.env.example` to `.env`. Set the directories, the database
   passwords, and `NEXTCLOUD_TRUSTED_DOMAINS` (your domain; separate several
   domains with spaces). `VIRTUAL_HOST` is only read by nginx-proxy-style
   proxies; Traefik ignores it.

2. Create the external network and start the stack:

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

3. Route the reverse proxy to `nextcloud:80`;
   `traefik/dynamic.example/nextcloud.yml` has a Traefik example.

4. Open the site and complete the installer: create the administrator
   account, choose MySQL/MariaDB, and enter the database user, password, and
   name from `.env` with `mariadb` as the database host.

5. Under Administration settings → Basic settings, set background jobs to
   "Cron", since the `cron` container runs them.

## Notes

- Behind an HTTPS proxy, tell Nextcloud to generate HTTPS links:

    ```sh
    docker exec -u www-data nextcloud php occ config:system:set overwriteprotocol --value=https
    ```

- Nextcloud upgrades one major version at a time. Change the `app` and `cron`
  image tags together.
- For a backup, turn on maintenance mode
  (`docker exec -u www-data nextcloud php occ maintenance:mode --on`), dump the
  database with `mysqldump`, copy `APP_DIR`, then turn maintenance mode off.

## Related blog posts

These posts describe how this service is deployed and used. Their
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Building a Personal Cloud Network Disk using Nextcloud and Docker](https://blog.jinli.io/en/p/building-a-personal-cloud-network-disk-using-nextcloud-and-docker/) ([中文](https://blog.jinli.io/p/使用nextcloud和docker自建个人云网盘/))
- [Google Photo Alternative: Using Nextcloud to Create a Personal Cloud Photo Album That Can Be Synchronized Across Multiple Devices](https://blog.jinli.io/en/p/google-photo-alternative-using-nextcloud-to-create-a-personal-cloud-photo-album-that-can-be-synchronized-across-multiple-devices/) ([中文](https://blog.jinli.io/p/google-photo替代品使用nextcloud实现可多设备同步的个人云相册/))
