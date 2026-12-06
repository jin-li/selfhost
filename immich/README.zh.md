# Immich

[English](README.md) | 简体中文

[Immich](https://immich.app/)是一个照片和视频库，可以从手机App自动备份。这个配置基于上游的[Docker Compose文件](https://docs.immich.app/install/docker-compose)，并把容器接入外部网络`traefik-net`。

| 服务 | 用途 |
| --- | --- |
| `immich-server` | 网页界面和API，端口2283 |
| `immich-machine-learning` | 人脸识别和智能搜索 |
| `redis` | Valkey缓存和任务队列 |
| `database` | 带有Immich所需向量扩展的PostgreSQL |

| 路径 | 用途 |
| --- | --- |
| `UPLOAD_LOCATION` → `/data` | 照片、视频、缩略图和数据库导出文件 |
| `DB_DATA_LOCATION` → `/var/lib/postgresql/data` | PostgreSQL数据 |
| `model-cache`卷 | 机器学习模型，丢失后会重新下载 |

## 使用方法

1. 复制`.env.example`为`.env`，设置两个目录、数据库密码（上游建议只用字母和数字）和`IMMICH_VERSION`。

2. 创建外部网络并启动：

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

3. 把反向代理转发到`immich:2283`，并允许上传大文件，`traefik/dynamic.example/immich.yml`里有Traefik的示例。打开网站，创建管理员账户。

## 注意事项

- 四个容器都接入了`traefik-net`，所以这个网络中的其他容器也能访问数据库和Valkey。请使用强密码。
- 硬件加速转码和机器学习需要上游的`hwaccel.*.yml`文件，这里没有包含。参见`docker-compose.yml`中被注释掉的`extends`部分。
- 修改`IMMICH_VERSION`前请先阅读[发布说明](https://github.com/immich-app/immich/releases)，Immich的新版本可能包含不兼容的改动。
- 请备份`UPLOAD_LOCATION`。Immich默认会把数据库导出到其中的`backups`目录。
