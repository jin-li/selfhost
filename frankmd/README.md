# FrankMD

English | [简体中文](README.zh.md)

[FrankMD](https://github.com/akitaonrails/FrankMD) is a browser-based Markdown
editor that keeps notes as plain files in a directory on the server.

| Path | Purpose |
| --- | --- |
| `NOTES_PATH_HOST` → `/rails/notes` | Markdown notes |
| `IMAGES_PATH_HOST` → `/rails/images` | Local images to browse and insert |

## Usage

1. Copy `.env.example` to `.env`, set the two directories, and generate a
   secret key:

    ```sh
    cp .env.example .env
    echo "SECRET_KEY_BASE=$(openssl rand -hex 64)" >> .env
    ```

    Remove the empty `SECRET_KEY_BASE=` line copied from the example. The
    container runs as UID/GID 1000 unless you set `UID` and `GID` in `.env`;
    use the owner of the notes directory.

2. Create the external network and start the container:

    ```sh
    docker network create traefik-net
    docker compose up -d
    ```

3. Route the reverse proxy to `frankmd:80`. No host port is published; for
   local use, uncomment the `ports` section (default port 7591).

## Notes

- Put authentication in front of FrankMD before exposing it, for example the
  Authelia middleware used in `traefik/dynamic.example/frankmd.yml`.
- Optional features are configured with the variables listed in
  `docker-compose.yml`: S3 image uploads, YouTube and Google image search,
  AI grammar checking (Ollama, OpenRouter, Anthropic, Gemini, or OpenAI), and
  the interface language (`FRANKMD_LOCALE`). Leave them empty to disable.
- The container health check requests `/up`.
- Stop FrankMD before copying the notes and images directories for a backup.
