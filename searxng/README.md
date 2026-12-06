# SearXNG

English | [简体中文](README.zh.md)

[SearXNG](https://docs.searxng.org/) is a metasearch engine that queries many
search services and returns combined results without tracking users.

| Path | Purpose |
| --- | --- |
| `searxng/` → `/etc/searxng` (read-only) | `settings.yml`, which you provide |
| `searxng_data/` → `/var/cache/searxng` | Cache |

## Usage

1. Create `searxng/settings.yml` (run `mkdir -p searxng` first in a fresh
   clone). A minimal file that keeps the upstream defaults:

    ```yaml
    use_default_settings: true
    server:
      secret_key: "replace with the output of: openssl rand -hex 32"
      limiter: false
    ```

    The full list of options is in the upstream
    [settings documentation](https://docs.searxng.org/admin/settings/index.html).
    The repository's `.gitignore` excludes this file.

2. Copy `.env.example` to `.env` and set `SEARXNG_HOSTNAME` to the public host
   name; it becomes `SEARXNG_BASE_URL`. `CACHE_PATH` and `SETTINGS_FILE` are
   for external deployment tooling and are not read by this Compose file.

3. Create the external network and start the container:

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

4. Route the reverse proxy to `searxng:8080`.

## Notes

- To use SearXNG as a search backend for other tools, such as Open WebUI web
  search, enable the JSON format in `settings.yml`:

    ```yaml
    search:
      formats:
        - html
        - json
    ```

- The limiter needs a Valkey or Redis server, which this stack does not run.
  Enable it only after adding one.
- Container logs are limited to 1 MB.
