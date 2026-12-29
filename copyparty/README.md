# copyparty

[copyparty](https://github.com/9001/copyparty) file server configured as a
music inbox: upload audio and lyrics from any browser, then move reviewed
files into the music library. It pairs with a browser tag editor such as
[Tagr](../tagr/README.md) working on the same inbox.

`cfg/copyparty.conf` expects an authenticating reverse proxy (for example
Traefik with Authelia forward-auth) that sets the `Remote-User` and
`Remote-Groups` headers. Identity headers are accepted only from private
addresses, and a request without them gets no access, so a missing proxy
middleware fails closed. Do not publish the container port.

| Path | Purpose |
| --- | --- |
| `/w/inbox` from `INBOX_DIR` | Upload, browse, move out, delete |
| `/w/library` from `LIBRARY_DIR` | Upload, move in and out; no deletion |
| `/state` from `STATE_DIR`, or the `state` volume if unset | Rebuildable file index, thumbnails, session data |

Copy `.env.example` to `.env`, set the two directories and the UID/GID that
owns them, create the external `traefik-net` network, and start:

```sh
docker network create traefik-net
docker compose up -d
```

Route the proxy to `copyparty:3923`. Behind Cloudflare, also set
`xff-hdr: cf-connecting-ip` and `rproxy: 1`, and narrow `xff-src` to the proxy
so copyparty bans the real client instead of the proxy. `xff-src` also decides
who may send the identity headers: on a network shared by many containers,
list only the proxy's own fixed address, or any container there could claim
to be any user. Replace `@acct`
(every authenticated user) with a group such as `@admins` to restrict access.
Moves never overwrite an existing file. Uploads are chunked, so they pass
proxies that limit request size.

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Personal Music Library (2): Replacing Picard with Copyparty and Tagr](https://blog.jinli.io/en/p/personal-music-library-2-replacing-picard-with-copyparty-and-tagr/) ([中文](https://blog.jinli.io/p/个人音乐库二使用copyparty和tagr代替picard/))
