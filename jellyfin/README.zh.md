# Jellyfin

[English](README.md) | 简体中文

[Jellyfin](https://jellyfin.org/)是一个媒体服务器，可以管理和播放电影、剧集和音乐。这个配置使用[linuxserver.io的镜像](https://docs.linuxserver.io/images/docker-jellyfin/)。

| 路径 | 用途 |
| --- | --- |
| `APP_DIR/config` → `/config` | 设置、用户和媒体库元数据 |
| `MEDIA_DATA_DIR` → `/data/media` | 媒体文件 |

## 使用方法

复制`.env.example`为`.env`，设置`APP_DIR`、`MEDIA_DATA_DIR`和`TZ`，然后创建外部网络并启动容器：

```sh
cp .env.example .env
docker network create traefik-net
docker compose up -d
```

把反向代理转发到`jellyfin:8096`。容器没有映射宿主机端口。打开网站，完成初始设置向导，再从`/data/media`下的目录添加媒体库。

## 注意事项

- 容器以UID/GID 1000运行（Compose文件中的`PUID`/`PGID`），这个用户需要能读取媒体文件。
- 容器没有使用GPU。如果需要硬件转码，请添加设备（例如`/dev/dri`）或NVIDIA运行时，并在播放设置中开启。
- 没有映射局域网发现（UDP 7359）和DLNA的端口。
- 如果字幕中的中文显示为乱码，需要安装中文字体并在Jellyfin中设为备用字体，具体方法见下面的博客文章。
- 备份`APP_DIR`前先停止Jellyfin。

## 相关博客文章

这篇文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [使用jellyfin搭建个人线上影视库](https://blog.jinli.io/p/使用jellyfin搭建个人线上影视库/)（[English](https://blog.jinli.io/en/p/use-jellyfin-and-docker-to-build-a-personal-online-media-library/)）
