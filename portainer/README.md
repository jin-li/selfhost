# Portainer CE

English | [简体中文](README.zh.md)

[Portainer Community Edition](https://www.portainer.io/) is a web interface
for managing Docker containers, images, volumes, and networks. This stack
manages the local Docker engine through its socket and serves plain HTTP on
port 9000 (`--http-enabled`) for the reverse proxy.

| Path | Purpose |
| --- | --- |
| `PORTAINER_DATA_PATH` (default `./data`) → `/data` | Portainer database and settings |

## Usage

```sh
cp .env.example .env    # set PORTAINER_DATA_PATH, or delete it to use ./data
docker network create traefik-net
docker compose up -d
```

Route the reverse proxy to `portainer:9000`, open the site, and create the
administrator account. For security, Portainer stops waiting for the first
account after a few minutes; restart the container if the setup page times
out.

To manage other hosts with the [Edge Agent](../portainer-edge-agent/README.md),
also route a host name to `portainer:8000`, the Edge tunnel port.
`traefik/dynamic.example/portainer.yml` has examples for both routes.

## Notes

- Access to the Docker socket is equivalent to root access on the host.
  Protect the Portainer login and keep it behind HTTPS.
- `--no-analytics` turns off anonymous usage statistics.
- Stop Portainer before copying its data directory for a backup.

## Related blog posts

These posts describe how this service is deployed and used. Their
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Container (2): The Best Practice Guide for Docker——docker-compose and Portainer](https://blog.jinli.io/en/p/container-2-the-best-practice-guide-for-dockerdocker-compose-and-portainer/) ([中文](https://blog.jinli.io/p/容器2docker最佳实践指南docker-compose和portainer/))
- [容器（8）：使用Portainer Agent监控远程电脑上的Docker容器](https://blog.jinli.io/p/容器8使用portainer-agent监控远程电脑上的docker容器/) (Chinese only)
