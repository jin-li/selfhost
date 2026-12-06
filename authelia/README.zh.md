# Authelia

[English](README.md) | 简体中文

[Authelia](https://www.authelia.com/)是一个身份验证服务，可以给其他服务加上单点登录和两步验证。Traefik等反向代理会把每个请求先交给Authelia判断是否放行（forward authentication），Authelia也可以作为OpenID Connect（OIDC）身份提供者。这个配置使用文件保存用户信息，用SQLite保存数据。

| 路径 | 用途 |
| --- | --- |
| `config/configuration.example.yml` | 主配置文件示例，复制为`config/configuration.yml` |
| `config/user.example.yml` | 用户数据库示例，复制为`config/users.yml` |
| `DATA_DIR/data` → `/data` | SQLite数据库、日志文件和文件形式的通知 |

## 使用方法

1. 复制示例文件，并在`.env`中设置`DATA_DIR`和`TZ`：

    ```sh
    cp .env.example .env
    cp config/configuration.example.yml config/configuration.yml
    cp config/user.example.yml config/users.yml
    ```

    `.env.example`中的`CONFIGURATION_FILE`和`USERS_FILE`是给外部部署工具用的，这个Compose文件直接挂载`./config`目录。

2. 在`config/configuration.yml`中，把访问控制规则和会话cookie里的`example.com`换成自己的域名，并替换所有占位的密钥：`storage.encryption_key`、重置密码用的`jwt_secret`，以及保留`identity_providers`时OIDC的`hmac_secret`、私钥和客户端密钥。随机密钥可以用`openssl rand -hex 32`生成。不需要OIDC的话可以删掉这一节。

3. 在`config/users.yml`中添加用户。密码哈希可以这样生成：

    ```sh
    docker run --rm authelia/authelia:4.39.3 \
      authelia crypto hash generate argon2 --password 'your-password'
    ```

4. 创建外部网络并启动Authelia：

    ```sh
    docker network create traefik-net
    docker compose up -d
    ```

5. 把登录页面的域名（例如`authelia.example.com`）转发到`authelia:9091`，再给需要保护的服务加上forward-auth中间件。`traefik/dynamic.example/authelia.yml`和`traefik/dynamic.example/middlewares.yml`里有对应的Traefik示例。

## 注意事项

- `./config`以只读方式挂载，修改后需要重启容器。
- `config/`中的两个文件都包含密钥，不要提交到Git。
- 示例配置把重置密码的通知写到`/data/notifications.txt`。如果需要给用户发邮件，请配置SMTP。
- 备份`DATA_DIR`前先停止Authelia。

## 相关博客文章

这篇文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [身份验证：使用Authelia搭建私有的身份验证服务](https://blog.jinli.io/p/身份验证使用authelia搭建私有的身份验证服务/)（[English](https://blog.jinli.io/en/p/authentication-deploying-authelia-for-private-identity-service/)）
