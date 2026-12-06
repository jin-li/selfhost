# Portainer CE

[English](README.md) | 简体中文

[Portainer社区版](https://www.portainer.io/)是一个管理Docker容器、镜像、卷和网络的网页界面。这个配置通过Docker套接字管理本机的Docker，并在9000端口提供HTTP服务（`--http-enabled`），供反向代理使用。

| 路径 | 用途 |
| --- | --- |
| `PORTAINER_DATA_PATH`（默认`./data`） → `/data` | Portainer的数据库和设置 |

## 使用方法

```sh
cp .env.example .env    # 设置PORTAINER_DATA_PATH，或者删掉它以使用./data
docker network create traefik-net
docker compose up -d
```

把反向代理转发到`portainer:9000`，打开网站并创建管理员账户。出于安全考虑，Portainer只会等待几分钟来创建第一个账户；如果设置页面超时，重启容器即可。

如果要用[Edge Agent](../portainer-edge-agent/README.md)管理其他电脑，还需要把一个域名转发到Edge隧道端口`portainer:8000`。`traefik/dynamic.example/portainer.yml`中有这两个转发的示例。

## 注意事项

- 能访问Docker套接字就相当于拥有宿主机的root权限。请保护好Portainer的登录，并且只通过HTTPS访问。
- `--no-analytics`关闭了匿名使用统计。
- 备份数据目录前先停止Portainer。

## 相关博客文章

这些文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [容器（2）：docker最佳实践指南——docker-compose和Portainer](https://blog.jinli.io/p/容器2docker最佳实践指南docker-compose和portainer/)（[English](https://blog.jinli.io/en/p/container-2-the-best-practice-guide-for-dockerdocker-compose-and-portainer/)）
- [容器（8）：使用Portainer Agent监控远程电脑上的Docker容器](https://blog.jinli.io/p/容器8使用portainer-agent监控远程电脑上的docker容器/)
