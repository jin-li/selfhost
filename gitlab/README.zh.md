# GitLab

[English](README.md) | 简体中文

[GitLab](https://about.gitlab.com/)是一个Git代码托管和DevOps平台。这个配置运行Omnibus版的`gitlab/gitlab-ee`镜像，没有许可证时提供免费版的功能。容器内自带的Nginx在80端口提供HTTP服务，TLS应在反向代理处终止。

| 路径 | 用途 |
| --- | --- |
| `APP_DIR/config` → `/etc/gitlab` | `gitlab.rb`和自动生成的密钥文件（`gitlab-secrets.json`） |
| `APP_DIR/logs` → `/var/log/gitlab` | 日志 |
| `APP_DIR/data` → `/var/opt/gitlab` | 代码仓库、数据库和上传的文件 |

## 使用方法

1. 复制`.env.example`为`.env`，设置`HOST_DOMAIN_NAME`、`APP_DIR`和`TZ`。

2. 创建外部网络并启动GitLab：

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

    第一次启动需要几分钟，可以用`docker compose logs -f`查看进度。

3. 把反向代理转发到`gitlab:80`，`traefik/dynamic.example/gitlab.yml`里有Traefik的示例。

4. 查看`root`用户的初始密码（这个文件会在24小时后删除）：

    ```sh
    docker exec gitlab grep 'Password:' /etc/gitlab/initial_root_password
    ```

## 注意事项

- `external_url`设置为`http://HOST_DOMAIN_NAME`。如果用户通过反向代理用HTTPS访问GitLab，请在`GITLAB_OMNIBUS_CONFIG`中把它改为`https://...`，并保留`nginx['listen_https'] = false`，让GitLab在代理后面仍然用HTTP监听。
- 通过SSH使用Git时走宿主机的10022端口，例如`ssh://git@git.example.com:10022/group/project.git`。
- 备份可以用`docker exec -t gitlab gitlab-backup create`。备份中不包括`gitlab.rb`和`gitlab-secrets.json`，需要另外从`APP_DIR/config`复制。
- 修改镜像版本时请遵循GitLab的[升级路径](https://docs.gitlab.com/update/upgrade_paths/)，有些版本不能跳过。

## 相关博客文章

这篇文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [使用GitLab和docker搭建个人代码仓库](https://blog.jinli.io/p/使用gitlab和docker搭建个人代码仓库/)（[English](https://blog.jinli.io/en/p/use-gitlab-and-docker-to-build-a-personal-code-repository/)）
