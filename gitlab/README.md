# GitLab

English | [简体中文](README.zh.md)

[GitLab](https://about.gitlab.com/) is a Git hosting and DevOps platform. This
stack runs the Omnibus `gitlab/gitlab-ee` image; without a license it provides
the free tier features. The bundled Nginx serves plain HTTP on port 80 inside
the container, and TLS is expected to end at the reverse proxy.

| Path | Purpose |
| --- | --- |
| `APP_DIR/config` → `/etc/gitlab` | `gitlab.rb` and generated secrets (`gitlab-secrets.json`) |
| `APP_DIR/logs` → `/var/log/gitlab` | Logs |
| `APP_DIR/data` → `/var/opt/gitlab` | Repositories, database, uploads |

## Usage

1. Copy `.env.example` to `.env` and set `HOST_DOMAIN_NAME`, `APP_DIR`, and
   `TZ`.

2. Create the external network and start GitLab:

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

    The first start takes several minutes. Follow it with
    `docker compose logs -f`.

3. Route the reverse proxy to `gitlab:80`; `traefik/dynamic.example/gitlab.yml`
   has a Traefik example.

4. Read the initial `root` password (the file is deleted after 24 hours):

    ```sh
    docker exec gitlab grep 'Password:' /etc/gitlab/initial_root_password
    ```

## Notes

- `external_url` is set to `http://HOST_DOMAIN_NAME`. If users reach GitLab
  over HTTPS through the proxy, change it to `https://...` in
  `GITLAB_OMNIBUS_CONFIG` and keep `nginx['listen_https'] = false` so that
  GitLab still listens on plain HTTP behind the proxy.
- Git over SSH uses host port 10022, for example
  `ssh://git@git.example.com:10022/group/project.git`.
- Back up with `docker exec -t gitlab gitlab-backup create`. The backup does
  not include `gitlab.rb` and `gitlab-secrets.json`; copy those from
  `APP_DIR/config` separately.
- Follow GitLab's [upgrade path](https://docs.gitlab.com/update/upgrade_paths/)
  when changing the image tag; some versions cannot be skipped.

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Use Gitlab and docker to Build a Personal Code Repository](https://blog.jinli.io/en/p/use-gitlab-and-docker-to-build-a-personal-code-repository/) ([中文](https://blog.jinli.io/p/使用gitlab和docker搭建个人代码仓库/))
