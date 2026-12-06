# ttyd

English | [简体中文](README.zh.md)

[ttyd](https://github.com/tsl0922/ttyd) shares a terminal in the browser. This
stack gives a login shell **on the host**, not inside a container: an Ubuntu
container installs ttyd at each start, then uses `nsenter` to enter the
namespaces of the host's PID 1 and runs `su - USERNAME`.

> [!WARNING]
> The container is privileged and shares the host PID namespace. Anyone who
> can open the page gets a shell as `USERNAME` without a password prompt, or
> a root shell if `USERNAME` is `root`. Never expose it without strong
> authentication in front of it.

## Usage

1. Copy `.env.example` to `.env` and set `USERNAME` to a host user.
   `FONT_FAMILY` is applied in the browser, so the font must be installed on
   the computer you browse from.

2. Create the external network and start the container:

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

3. Route the reverse proxy to `ttyd:7681` behind authentication;
   `traefik/dynamic.example/ttyd.yml` uses a `ttyd-auth` middleware for this.

## Notes

- Each start runs `apt update` and `apt install`, so the container needs
  internet access and takes a moment before the terminal is ready. The ttyd
  version comes from the Ubuntu 24.04 repositories.
- `-W` makes the terminal writable; without it, the page is read-only.
