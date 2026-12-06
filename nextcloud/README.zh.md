# Nextcloud

[English](README.md) | 简体中文

[Nextcloud](https://nextcloud.com/)提供文件同步和分享、日历、通讯录等协作功能。这个配置使用官方的`nextcloud` Apache镜像和MariaDB数据库。

| 服务 | 用途 |
| --- | --- |
| `mariadb` | 数据库 |
| `app` | 运行在Apache上的Nextcloud，端口80 |
| `cron` | 每5分钟运行一次Nextcloud的后台任务 |

| 路径 | 用途 |
| --- | --- |
| `APP_DIR/app` → `/var/www/html` | 程序、`config/`、应用、主题，以及`data/`中的用户文件 |
| `DATABASE_DIR/db` → `/var/lib/mysql` | MariaDB数据 |

## 使用方法

1. 复制`.env.example`为`.env`。设置目录、数据库密码和`NEXTCLOUD_TRUSTED_DOMAINS`（你的域名，多个域名用空格分隔）。`VIRTUAL_HOST`只有nginx-proxy一类的代理会读取，Traefik不使用它。

2. 创建外部网络并启动：

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

3. 把反向代理转发到`nextcloud:80`，`traefik/dynamic.example/nextcloud.yml`里有Traefik的示例。

4. 打开网站，完成安装向导：创建管理员账户，选择MySQL/MariaDB，填入`.env`中的数据库用户、密码和数据库名，数据库主机填`mariadb`。

5. 在“管理设置”→“基本设置”中把后台任务设为“Cron”，因为`cron`容器会运行这些任务。

## 注意事项

- 在HTTPS反向代理后面时，需要让Nextcloud生成HTTPS链接：

    ```sh
    docker exec -u www-data nextcloud php occ config:system:set overwriteprotocol --value=https
    ```

- Nextcloud每次只能升级一个大版本。`app`和`cron`的镜像版本要一起修改。
- 备份时先打开维护模式（`docker exec -u www-data nextcloud php occ maintenance:mode --on`），用`mysqldump`导出数据库，复制`APP_DIR`，最后关闭维护模式。

## 相关博客文章

这些文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [使用Nextcloud和docker自建个人云网盘](https://blog.jinli.io/p/使用nextcloud和docker自建个人云网盘/)（[English](https://blog.jinli.io/en/p/building-a-personal-cloud-network-disk-using-nextcloud-and-docker/)）
- [Google Photo替代品：使用Nextcloud实现可多设备同步的个人云相册](https://blog.jinli.io/p/google-photo替代品使用nextcloud实现可多设备同步的个人云相册/)（[English](https://blog.jinli.io/en/p/google-photo-alternative-using-nextcloud-to-create-a-personal-cloud-photo-album-that-can-be-synchronized-across-multiple-devices/)）
