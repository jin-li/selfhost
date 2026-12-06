# Calibre-Web

English | [简体中文](README.zh.md)

[Calibre-Web](https://github.com/janeczku/calibre-web) is a web application
for browsing, reading, and downloading ebooks from a Calibre library. This
stack uses the [linuxserver.io image](https://docs.linuxserver.io/images/docker-calibre-web/).

| Path | Purpose |
| --- | --- |
| `DATA_DIR` → `/config` | Calibre-Web settings database and logs |
| `LIBRARY_DIR` → `/books` | Calibre library: `metadata.db` and the book files |

## Usage

Copy `.env.example` to `.env`, set `DATA_DIR`, `LIBRARY_DIR`, and `TZ`, then
create the external network and start the container:

```sh
cp .env.example .env
docker network create traefik-net
docker compose up -d
```

Route the reverse proxy to `calibre-web:8083`;
`traefik/dynamic.example/calibre.yml` has a Traefik example. No host port is
published.

Log in with the default account `admin` / `admin123` and change the password
right away. Set the database location to `/books`. That folder needs a Calibre
`metadata.db`: copy an existing Calibre library there, or create an empty one
with the Calibre desktop application.

## Notes

- The container runs as UID/GID 1000 (`PUID`/`PGID` in the Compose file).
  That user must be able to write to both directories; change the values if
  your files belong to another user.
- Stop the container before copying both directories for a backup, so the
  library and the settings database stay consistent.

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Build a Private Digital Library with calibre-web and docker](https://blog.jinli.io/en/p/build-a-private-digital-library-with-calibre-web-and-docker/) ([中文](https://blog.jinli.io/p/使用calibre-web和docker自建个人数字图书馆/))
