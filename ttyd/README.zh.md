# ttyd

[English](README.md) | 简体中文

[ttyd](https://github.com/tsl0922/ttyd)可以在浏览器中共享终端。这个配置提供的是**宿主机上**的登录shell，而不是容器里的：一个Ubuntu容器在每次启动时安装ttyd，然后用`nsenter`进入宿主机PID 1所在的命名空间，再运行`su - USERNAME`。

> [!WARNING]
> 这个容器是特权容器，并且共享宿主机的PID命名空间。任何能打开这个页面的人都可以不输入密码就得到`USERNAME`用户的shell；如果`USERNAME`是`root`，得到的就是root shell。在前面没有可靠的身份验证时，绝不要对外开放。

## 使用方法

1. 复制`.env.example`为`.env`，把`USERNAME`设为宿主机上的一个用户。`FONT_FAMILY`在浏览器中生效，所以字体需要安装在你用来访问的电脑上。

2. 创建外部网络并启动容器：

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

3. 把反向代理转发到`ttyd:7681`，并加上身份验证。`traefik/dynamic.example/ttyd.yml`中使用了`ttyd-auth`中间件。

## 注意事项

- 每次启动都会运行`apt update`和`apt install`，所以容器需要能访问互联网，终端也要等一会儿才能使用。ttyd的版本由Ubuntu 24.04的软件源决定。
- `-W`让终端可以输入；去掉它的话，页面是只读的。
