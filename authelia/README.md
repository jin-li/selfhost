# Authelia

English | [简体中文](README.zh.md)

[Authelia](https://www.authelia.com/) is an authentication server that adds
single sign-on and two-factor authentication to other services. A reverse
proxy such as Traefik asks Authelia whether each request is allowed (forward
authentication), and Authelia can also act as an OpenID Connect provider. This
stack uses a file-based user database and SQLite storage.

| Path | Purpose |
| --- | --- |
| `config/configuration.example.yml` | Example main configuration; copy to `config/configuration.yml` |
| `config/user.example.yml` | Example user database; copy to `config/users.yml` |
| `DATA_DIR/data` → `/data` | SQLite database, log file, and file-based notifications |

## Usage

1. Copy the examples and set `DATA_DIR` and `TZ` in `.env`:

    ```sh
    cp .env.example .env
    cp config/configuration.example.yml config/configuration.yml
    cp config/user.example.yml config/users.yml
    ```

    `CONFIGURATION_FILE` and `USERS_FILE` in `.env.example` are for external
    deployment tooling; this Compose file mounts `./config` directly.

2. In `config/configuration.yml`, replace `example.com` with your domain in
   the access control rules and session cookies, and replace every placeholder
   secret: `storage.encryption_key`, the reset-password `jwt_secret`, and, if
   you keep the `identity_providers` section, the OIDC `hmac_secret`, private
   key, and client secrets. `openssl rand -hex 32` generates a random secret.
   Remove the OIDC section if you do not need it.

3. Add users to `config/users.yml`. Generate password hashes with:

    ```sh
    docker run --rm authelia/authelia:4.39.3 \
      authelia crypto hash generate argon2 --password 'your-password'
    ```

4. Create the external network and start Authelia:

    ```sh
    docker network create traefik-net
    docker compose up -d
    ```

5. Route the login portal (for example `authelia.example.com`) to
   `authelia:9091`, and add a forward-auth middleware to the services you want
   to protect. `traefik/dynamic.example/authelia.yml` and
   `traefik/dynamic.example/middlewares.yml` contain matching Traefik examples.

## Notes

- `./config` is mounted read-only; restart the container after editing it.
- Both files in `config/` contain secrets. Keep them out of Git.
- The example notifier writes password-reset messages to
  `/data/notifications.txt`. Configure SMTP if users should receive email.
- Stop Authelia before copying `DATA_DIR` for a backup.

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Authentication: Deploying Authelia for Private Identity Service](https://blog.jinli.io/en/p/authentication-deploying-authelia-for-private-identity-service/) ([中文](https://blog.jinli.io/p/身份验证使用authelia搭建私有的身份验证服务/))
