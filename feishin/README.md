# Feishin

Feishin is a browser-based music player for Navidrome and other compatible
music servers. This stack serves only the web application; the browser talks
directly to the configured server URL.

Copy `.env.example` to `.env`, set the public music-server URL, create the
external `traefik-net` network, and start the service:

```sh
docker network create traefik-net
docker compose up -d
```

The container listens on port 9180 inside the proxy network and does not
publish a host port. `SERVER_LOCK=true` keeps the configured server fixed while
still allowing each user to enter their own account credentials. Analytics are
disabled.

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Personal Music Library (1): Building with Navidrome, Feishin, and Picard](https://blog.jinli.io/en/p/building-a-personal-music-library-with-navidrome-feishin-and-picard/) ([中文](https://blog.jinli.io/p/使用navidromefeishin和picard搭建个人音乐库/))
