# Label Studio

English | [简体中文](README.zh.md)

[Label Studio](https://labelstud.io/) is a data labeling tool for text,
images, audio, and video. This stack runs it with PostgreSQL from the
[pgautoupgrade](https://github.com/pgautoupgrade/docker-pgautoupgrade) image,
which upgrades an older data directory to PostgreSQL 13 when it starts.

| Path | Purpose |
| --- | --- |
| `APP_DATA` → `/label-studio/data` | Uploaded files, exports, and media |
| `DB_DATA` → `/var/lib/postgresql/data` | PostgreSQL data |

## Usage

1. Copy `.env.example` to `.env` and set:

    | Variable | Meaning |
    | --- | --- |
    | `APP_DATA`, `DB_DATA` | Data directories |
    | `CSRF_TRUSTED_ORIGINS` | Public origin with scheme, for example `https://label.example.com` |
    | `DJANGO_ALLOWED_HOSTS` | Public host name, for example `label.example.com` |
    | `POSTGRES_USERNAME`, `POSTGRES_PASSWORD` | Database account |

2. Create the external network and start the stack:

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

3. Route the reverse proxy to `label:8000`, or open `http://localhost:8001`
   locally, and sign up for the first account.

## Notes

- Port 8001 is published on all host interfaces. Remove the `ports` section
  if the service is only reached through the reverse proxy.
- The application does not run as root. If it cannot write to `APP_DATA`,
  give the directory to the image's user (UID 1001 in current images).
- Anyone who can open the page can sign up. To allow sign-up only through
  invitation links, add `LABEL_STUDIO_DISABLE_SIGNUP_WITHOUT_LINK=true` to the
  `app` environment.
- Back up with a database dump and a copy of `APP_DATA`:

    ```sh
    docker exec label-db pg_dump -U postgres postgres > label-studio.sql
    ```

    Replace `postgres` after `-U` if you changed `POSTGRES_USERNAME`.
