# Navidrome

[English](README.md) | 简体中文

[Navidrome](https://www.navidrome.org/)是一个音乐服务器，自带网页播放器，并提供兼容Subsonic的API，因此可以配合[Feishin](../feishin/README.md)和手机上的Subsonic客户端使用。

| 路径 | 用途 |
| --- | --- |
| `DATA_DIR` → `/data` | 数据库和缓存 |
| `MUSIC_DIR` → `/music`（只读） | 音乐文件 |

## 使用方法

复制`.env.example`为`.env`，设置`DATA_DIR`、`MUSIC_DIR`和`TZ`，然后创建外部网络并启动容器：

```sh
cp .env.example .env
docker network create traefik-net
docker compose up -d
```

把反向代理转发到`navidrome:4533`。容器没有映射宿主机端口。第一次访问时创建管理员账户。

## 多曲库

`MUSIC_FOLDER`设置`/music`挂载目录中的默认曲库，默认值是`/music`。如果想在同一个音乐目录下放多个曲库，可以把它设为一个子目录，例如`/music/songs`，再在Settings → Libraries中添加同级的目录，例如`/music/instrumental`。不同曲库的目录不能互相包含。管理员以外的用户需要在Settings → Users中设置可以访问的曲库。

## 注意事项

- 容器以`1000:100`运行（Compose文件中的`user:`），这个用户需要能读取`MUSIC_DIR`，并能写入`DATA_DIR`。
- 音乐目录以只读方式挂载，Navidrome不会修改音乐文件。[copyparty](../copyparty/README.md)和[Tagr](../tagr/README.md)可以往音乐目录上传文件和修改标签。
- 新文件由文件监视器发现，另外每小时完整扫描一次（`ND_SCANNER_SCHEDULE`）。登录会话24小时后过期。
- 备份`DATA_DIR`前先停止Navidrome。

## 相关博客文章

这些文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [个人音乐库（一）：使用Navidrome、Feishin和Picard搭建](https://blog.jinli.io/p/使用navidromefeishin和picard搭建个人音乐库/)（[English](https://blog.jinli.io/en/p/building-a-personal-music-library-with-navidrome-feishin-and-picard/)）
- [个人音乐库（二）：使用Copyparty和Tagr代替Picard](https://blog.jinli.io/p/个人音乐库二使用copyparty和tagr代替picard/)（[English](https://blog.jinli.io/en/p/personal-music-library-2-replacing-picard-with-copyparty-and-tagr/)）
