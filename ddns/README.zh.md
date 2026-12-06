# DDNS

[English](README.md) | 简体中文

[NewFuture/DDNS](https://github.com/NewFuture/DDNS)会把DNS记录更新为宿主机当前的公网IP地址，支持Cloudflare、DNSPod、阿里云DNS等多种DNS服务商。容器使用宿主机网络（host networking），这样才能检测到宿主机自己的IPv4和IPv6地址。

## 使用方法

1. 从示例创建配置文件：

    ```sh
    cp config/config.example.json config/config.json
    ```

2. 编辑`config/config.json`：

    | 配置项 | 含义 |
    | --- | --- |
    | `dns` | DNS服务商，例如`cloudflare` |
    | `token` | 服务商的API令牌；Cloudflare需要一个能修改该域名DNS记录的令牌 |
    | `index4`、`index6` | 获取IPv4和IPv6地址的方式；`public`通过外部服务查询，`url:<地址>`从指定网址读取 |
    | `ipv4`、`ipv6` | 需要更新A记录和AAAA记录的域名 |
    | `ttl` | 记录的TTL，单位为秒 |
    | `proxied` | 仅Cloudflare：记录是否经过Cloudflare代理 |

    完整的配置项见[上游文档](https://ddns.newfuture.cc/)。

3. 启动容器并查看日志：

    ```sh
    docker compose up -d
    docker compose logs -f ddns
    ```

## 注意事项

- `config/config.json`包含API令牌。仓库的`.gitignore`已经排除了这个文件，不要把它提交到Git。

## 相关博客文章

这篇文章介绍了如何用Cloudflare把域名解析到服务器，以及如何用bash脚本动态更新解析记录。这个配置用容器完成同样的工作。

- [动态域名解析--Cloudflare](https://blog.jinli.io/p/动态域名解析--cloudflare/)（[English](https://blog.jinli.io/en/p/dynamic-domain-name-system--cloudflare/)）
