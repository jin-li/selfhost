# Navidrome

English | [简体中文](README.zh.md)

[Navidrome](https://www.navidrome.org/) is a music server with a built-in web
player and a Subsonic-compatible API, so it works with clients such as
[Feishin](../feishin/README.md) and mobile Subsonic apps.

| Path | Purpose |
| --- | --- |
| `DATA_DIR` → `/data` | Database and cache |
| `MUSIC_DIR` → `/music` (read-only) | Music files |

## Usage

Copy `.env.example` to `.env`, set `DATA_DIR`, `MUSIC_DIR`, and `TZ`, then
create the external network and start the container:

```sh
cp .env.example .env
docker network create traefik-net
docker compose up -d
```

Route the reverse proxy to `navidrome:4533`. No host port is published. The
first visit creates the administrator account.

## Libraries

`MUSIC_FOLDER` sets the default library inside the `/music` mount and defaults
to `/music`. To keep several libraries under one music directory, point it at
a subfolder, for example `/music/songs`, and add sibling folders such as
`/music/instrumental` under Settings → Libraries. Libraries must not overlap.
Users other than administrators get access to libraries under Settings →
Users.

## Notes

- The container runs as `1000:100` (`user:` in the Compose file). That user
  must be able to read `MUSIC_DIR` and write `DATA_DIR`.
- The music folder is mounted read-only, so Navidrome never changes your
  files. The [copyparty](../copyparty/README.md) and [Tagr](../tagr/README.md)
  stacks can upload files and edit tags in the music directory.
- New files are picked up by the file watcher, with a full scan every hour
  (`ND_SCANNER_SCHEDULE`). Sessions expire after 24 hours.
- Stop Navidrome before copying `DATA_DIR` for a backup.

## Related blog posts

These posts describe how this service is deployed and used. Their
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Personal Music Library (1): Building with Navidrome, Feishin, and Picard](https://blog.jinli.io/en/p/building-a-personal-music-library-with-navidrome-feishin-and-picard/) ([中文](https://blog.jinli.io/p/使用navidromefeishin和picard搭建个人音乐库/))
- [Personal Music Library (2): Replacing Picard with Copyparty and Tagr](https://blog.jinli.io/en/p/personal-music-library-2-replacing-picard-with-copyparty-and-tagr/) ([中文](https://blog.jinli.io/p/个人音乐库二使用copyparty和tagr代替picard/))
