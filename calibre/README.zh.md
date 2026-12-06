# Calibre-Web

[English](README.md) | 简体中文

[Calibre-Web](https://github.com/janeczku/calibre-web)是一个网页应用，可以浏览、在线阅读和下载Calibre书库中的电子书。这个配置使用[linuxserver.io的镜像](https://docs.linuxserver.io/images/docker-calibre-web/)。

| 路径 | 用途 |
| --- | --- |
| `DATA_DIR` → `/config` | Calibre-Web的设置数据库和日志 |
| `LIBRARY_DIR` → `/books` | Calibre书库：`metadata.db`和电子书文件 |

## 使用方法

复制`.env.example`为`.env`，设置`DATA_DIR`、`LIBRARY_DIR`和`TZ`，然后创建外部网络并启动容器：

```sh
cp .env.example .env
docker network create traefik-net
docker compose up -d
```

把反向代理转发到`calibre-web:8083`，`traefik/dynamic.example/calibre.yml`里有Traefik的示例。容器没有映射宿主机端口。

用默认账户`admin` / `admin123`登录，并马上修改密码。把数据库位置设为`/books`。这个目录里需要有Calibre的`metadata.db`：可以把已有的Calibre书库复制过去，也可以用Calibre桌面程序新建一个空书库。

## 注意事项

- 容器以UID/GID 1000运行（Compose文件中的`PUID`/`PGID`），这个用户需要能写入两个目录。如果文件属于其他用户，请修改这两个值。
- 备份前先停止容器，再复制两个目录，这样书库和设置数据库能保持一致。

## 相关博客文章

这篇文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [使用calibre-web和docker自建个人数字图书馆](https://blog.jinli.io/p/使用calibre-web和docker自建个人数字图书馆/)（[English](https://blog.jinli.io/en/p/build-a-private-digital-library-with-calibre-web-and-docker/)）
