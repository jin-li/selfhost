# Jellyfin

English | [简体中文](README.zh.md)

[Jellyfin](https://jellyfin.org/) is a media server for movies, TV shows, and
music. This stack uses the [linuxserver.io image](https://docs.linuxserver.io/images/docker-jellyfin/).

| Path | Purpose |
| --- | --- |
| `APP_DIR/config` → `/config` | Settings, users, and library metadata |
| `MEDIA_DATA_DIR` → `/data/media` | Media files |

## Usage

Copy `.env.example` to `.env`, set `APP_DIR`, `MEDIA_DATA_DIR`, and `TZ`, then
create the external network and start the container:

```sh
cp .env.example .env
docker network create traefik-net
docker compose up -d
```

Route the reverse proxy to `jellyfin:8096`. No host port is published. Open
the site, finish the setup wizard, and add libraries from folders under
`/data/media`.

## Notes

- The container runs as UID/GID 1000 (`PUID`/`PGID` in the Compose file),
  which needs read access to the media files.
- No GPU is passed to the container. For hardware transcoding, add the device
  (for example `/dev/dri`) or the NVIDIA runtime and enable it in the
  playback settings.
- Local network discovery (UDP 7359) and DLNA are not published.
- If subtitles show garbled CJK characters, install a CJK font and set it as
  the fallback font in Jellyfin; the related blog post shows how.
- Stop Jellyfin before copying `APP_DIR` for a backup.

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Use Jellyfin and docker to Build a Personal Online Media Library](https://blog.jinli.io/en/p/use-jellyfin-and-docker-to-build-a-personal-online-media-library/) ([中文](https://blog.jinli.io/p/使用jellyfin搭建个人线上影视库/))
