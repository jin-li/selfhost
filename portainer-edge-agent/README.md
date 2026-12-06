# Portainer Edge Agent

English | [简体中文](README.zh.md)

The [Portainer Edge Agent](https://docs.portainer.io/admin/environments/add/docker/edge)
lets a [Portainer](../portainer/README.md) server manage Docker on a remote
host. The agent connects out to the server, so the remote host needs no
inbound ports or reverse proxy.

## Usage

1. In Portainer, go to Environments → Add environment → Docker Standalone →
   Edge Agent Standard, enter the Portainer server URL, and create the
   environment. Copy `EDGE_ID` and `EDGE_KEY` from the generated command.

2. On the remote host, copy `.env.example` to `.env` and set:

    | Variable | Meaning |
    | --- | --- |
    | `EDGE_ID` | Environment ID from Portainer |
    | `EDGE_KEY` | Edge key from Portainer |
    | `EDGE_POLL_INTERVAL` | Polling interval passed to the agent, for example `30` |

3. Start the agent:

    ```sh
    cp .env.example .env
    docker compose up -d
    ```

    The environment shows as connected in Portainer after the first check-in.

## Notes

- The Edge key encodes the server URL and the tunnel address (port 8000 on
  the server). If a proxy in front of the server only forwards HTTPS, for
  example Cloudflare Tunnel, route a separate host name to the tunnel port
  and put that address into the key. The related blog post shows how.
- `EDGE_INSECURE_POLL=1` skips TLS certificate verification when polling.
  Remove it if the server has a valid certificate.
- The agent mounts the Docker socket and `/var/lib/docker/volumes`, which
  gives the Portainer server full control of Docker on this host.

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [容器（8）：使用Portainer Agent监控远程电脑上的Docker容器](https://blog.jinli.io/p/容器8使用portainer-agent监控远程电脑上的docker容器/) (Chinese only)
