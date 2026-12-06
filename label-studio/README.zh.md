# Label Studio

[English](README.md) | 简体中文

[Label Studio](https://labelstud.io/)是一个数据标注工具，支持文本、图片、音频和视频。这个配置使用[pgautoupgrade](https://github.com/pgautoupgrade/docker-pgautoupgrade)镜像提供的PostgreSQL，它在启动时会把旧版本的数据目录升级到PostgreSQL 13。

| 路径 | 用途 |
| --- | --- |
| `APP_DATA` → `/label-studio/data` | 上传的文件、导出结果和媒体文件 |
| `DB_DATA` → `/var/lib/postgresql/data` | PostgreSQL数据 |

## 使用方法

1. 复制`.env.example`为`.env`，并设置：

    | 变量 | 含义 |
    | --- | --- |
    | `APP_DATA`、`DB_DATA` | 数据目录 |
    | `CSRF_TRUSTED_ORIGINS` | 带协议的公开地址，例如`https://label.example.com` |
    | `DJANGO_ALLOWED_HOSTS` | 公开的主机名，例如`label.example.com` |
    | `POSTGRES_USERNAME`、`POSTGRES_PASSWORD` | 数据库账户 |

2. 创建外部网络并启动：

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

3. 把反向代理转发到`label:8000`，或者在本地打开`http://localhost:8001`，然后注册第一个账户。

## 注意事项

- 8001端口映射在宿主机的所有网络接口上。如果只通过反向代理访问，可以删掉`ports`部分。
- 应用不以root用户运行。如果它无法写入`APP_DATA`，请把这个目录的所有者改为镜像中的用户（当前镜像中是UID 1001）。
- 任何能打开页面的人都可以注册。如果只允许通过邀请链接注册，可以在`app`的环境变量中加上`LABEL_STUDIO_DISABLE_SIGNUP_WITHOUT_LINK=true`。
- 备份时导出数据库，并复制`APP_DATA`：

    ```sh
    docker exec label-db pg_dump -U postgres postgres > label-studio.sql
    ```

    如果修改了`POSTGRES_USERNAME`，请替换`-U`后面的`postgres`。
