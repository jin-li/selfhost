# DDNS

English | [简体中文](README.zh.md)

[NewFuture/DDNS](https://github.com/NewFuture/DDNS) keeps DNS records pointed
at the host's current public IP address. It supports many DNS providers,
including Cloudflare, DNSPod, and Alibaba Cloud DNS. The container uses host
networking so that it can detect the host's own IPv4 and IPv6 addresses.

## Usage

1. Create the configuration file from the example:

    ```sh
    cp config/config.example.json config/config.json
    ```

2. Edit `config/config.json`:

    | Key | Meaning |
    | --- | --- |
    | `dns` | DNS provider, for example `cloudflare` |
    | `token` | Provider API token; for Cloudflare, a token that can edit DNS records in the zone |
    | `index4`, `index6` | How to detect the IPv4 and IPv6 address; `public` asks an external service, `url:<address>` reads it from the given URL |
    | `ipv4`, `ipv6` | Domain names whose A and AAAA records should be updated |
    | `ttl` | Record TTL in seconds |
    | `proxied` | Cloudflare only: whether the records go through the Cloudflare proxy |

    The full list of options is in the
    [upstream documentation](https://ddns.newfuture.cc/).

3. Start the container and check the log:

    ```sh
    docker compose up -d
    docker compose logs -f ddns
    ```

## Notes

- `config/config.json` contains the API token. The repository's `.gitignore`
  excludes it; keep it out of Git.

## Related blog posts

This post explains how to point a domain at a server with Cloudflare and
keep the record updated with a bash script. This stack does the same job with
a container.

- [Dynamic Domain Name System -- Cloudflare](https://blog.jinli.io/en/p/dynamic-domain-name-system--cloudflare/) ([中文](https://blog.jinli.io/p/动态域名解析--cloudflare/))
