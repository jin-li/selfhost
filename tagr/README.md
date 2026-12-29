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
bind mount instead of the container's filesystem. `/data` holds only Tagr's
SQLite index and edit history; the files remain the source of truth. It is a
Docker volume unless `DATA_DIR` names a folder, which is easier to back up. To
switch, stop the stack and copy the volume's contents first. The anonymous usage report and npm's update check are disabled.

The image entrypoint starts as root to set `/data` ownership, then drops to
`PUID`. If `PUID` already exists in the image (UID 1000 does), that user's own
group is used rather than `PGID`, so files Tagr creates get group 1000; edited
files keep their owner and group. Tagr does not rename `.lrc` sidecar files.

Behind a forward-auth proxy such as Traefik with Authelia, Tagr can sign
people in from the proxy's `Remote-User` header instead of its own login page
(Tagr 1.20.0 and later). Set `AUTH_PROXY_HEADER=Remote-User` and put the
proxy's own address in `AUTH_PROXY_ALLOWED_IPS`. Tagr checks the address of
the connection itself, but anything that connects from an allowed address can
claim to be any user. On a network shared by many containers, give the proxy a
fixed address on a small dedicated network and list only that address. The
name in `AUTH_USER` signs in as admin; other names need an account under
**Settings → Users**. Sign out at the proxy, not in Tagr. See the
[upstream guide](https://github.com/suitux/Tagr#single-sign-on-trusted-header).

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Personal Music Library (2): Replacing Picard with Copyparty and Tagr](https://blog.jinli.io/en/p/personal-music-library-2-replacing-picard-with-copyparty-and-tagr/) ([中文](https://blog.jinli.io/p/个人音乐库二使用copyparty和tagr代替picard/))
