# Chevereto-Free

[English](README.md) | 简体中文

[Chevereto-Free](https://github.com/rodber/chevereto-free)是一个自建图床服务。这个配置运行Chevereto-Free应用和一个MariaDB数据库。

| 路径 | 用途 |
| --- | --- |
| `APP_DIR/images` → `/var/www/html/images` | 上传的图片 |
| `APP_DIR/content` → `/var/www/html/content` | 网站内容和资源 |
| `DATABASE_DIR/database` → `/var/lib/mysql` | MariaDB数据 |

## 使用方法

1. 复制`.env.example`为`.env`，设置两个目录、`TZ`和各个密码。`CHEVERETO_DB_USER`、`CHEVERETO_DB_PASS`和`CHEVERETO_DB_NAME`要与`MYSQL_USER`、`MYSQL_PASSWORD`和`MYSQL_DATABASE`一致。`CHEVERETO_DB_HOST`保持为`database`，即数据库服务的名字；`CHEVERETO_DB_PORT`保持为MariaDB监听的端口3306。

2. 创建外部网络并启动：

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

3. 把反向代理转发到`chevereto-free_app:80`，`traefik/dynamic.example/chevereto.yml`里有Traefik的示例。打开网站，按照安装向导创建管理员账户。

## 注意事项

- TLS在反向代理处终止，所以设置了`CHEVERETO_HTTPS=0`。
- 内置的更新功能已关闭，更新时修改镜像版本即可。
- 数据库容器不接收WUD的更新提醒（`wud.watch=false`）。
- 备份时可以停止两个容器后复制`APP_DIR`和`DATABASE_DIR`，也可以在运行时用`mysqldump`导出数据库。

## 相关博客文章

这篇文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [使用Chevereto-free搭建私人图床](https://blog.jinli.io/p/使用chevereto-free搭建私人图床/)（[English](https://blog.jinli.io/en/p/use-chevereto-free-to-build-a-private-image-bed/)）
