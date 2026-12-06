# Tagr

[Tagr](https://github.com/suitux/tagr) is a browser-based editor for music
tags, cover art, and embedded lyrics, with MusicBrainz lookups and an edit
history that can be reverted. This stack points it at one inbox folder, for
example the upload folder of the [copyparty](../copyparty/README.md) stack.

Copy `.env.example` to `.env`, set the inbox directory, the public HTTPS URL,
an admin user, a password (`openssl rand -base64 24`), and a session secret
(`openssl rand -hex 32`), create the external `traefik-net` network, and start:

```sh
docker network create traefik-net
docker compose up -d
```

Route the reverse proxy to `tagr:3000`, log in, and start a scan. Tags are
written into the files in place. `MUSIC_FOLDERS=/music/inbox` restricts
scanning to the mount, so deleted songs go to `__tagr_trash__` inside the same
bind mount instead of the container's filesystem. The `data` volume holds
only Tagr's SQLite index and edit history; the files remain the source of
truth. The anonymous usage report and npm's update check are disabled.

The image entrypoint starts as root to set `/data` ownership, then drops to
`PUID`. If `PUID` already exists in the image (UID 1000 does), that user's own
group is used rather than `PGID`, so files Tagr creates get group 1000; edited
files keep their owner and group. Tagr does not rename `.lrc` sidecar files.

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Personal Music Library (2): Replacing Picard with Copyparty and Tagr](https://blog.jinli.io/en/p/personal-music-library-2-replacing-picard-with-copyparty-and-tagr/) ([中文](https://blog.jinli.io/p/个人音乐库二使用copyparty和tagr代替picard/))
