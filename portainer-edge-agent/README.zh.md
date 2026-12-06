# Portainer Edge Agent

[English](README.md) | 简体中文

[Portainer Edge Agent](https://docs.portainer.io/admin/environments/add/docker/edge)让[Portainer](../portainer/README.md)服务器可以管理远程电脑上的Docker。Agent主动连接服务器，所以远程电脑不需要开放端口，也不需要反向代理。

## 使用方法

1. 在Portainer中进入Environments → Add environment → Docker Standalone → Edge Agent Standard，填写Portainer服务器的地址并创建环境。从生成的命令中复制`EDGE_ID`和`EDGE_KEY`。

2. 在远程电脑上复制`.env.example`为`.env`，并设置：

    | 变量 | 含义 |
    | --- | --- |
    | `EDGE_ID` | Portainer中的环境ID |
    | `EDGE_KEY` | Portainer生成的Edge密钥 |
    | `EDGE_POLL_INTERVAL` | 传给Agent的轮询间隔，例如`30` |

3. 启动Agent：

    ```sh
    cp .env.example .env
    docker compose up -d
    ```

    Agent第一次连上服务器后，Portainer中会显示这个环境已连接。

## 注意事项

- Edge密钥中编码了服务器地址和隧道地址（服务器的8000端口）。如果服务器前面的代理只转发HTTPS，例如Cloudflare Tunnel，需要另外用一个域名转发隧道端口，并把这个地址写进密钥。具体方法见下面的博客文章。
- `EDGE_INSECURE_POLL=1`表示轮询时不验证TLS证书。如果服务器有有效的证书，可以删掉这一项。
- Agent挂载了Docker套接字和`/var/lib/docker/volumes`，因此Portainer服务器可以完全控制这台电脑上的Docker。

## 相关博客文章

这篇文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [容器（8）：使用Portainer Agent监控远程电脑上的Docker容器](https://blog.jinli.io/p/容器8使用portainer-agent监控远程电脑上的docker容器/)
