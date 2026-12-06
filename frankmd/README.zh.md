# FrankMD

[English](README.md) | 简体中文

[FrankMD](https://github.com/akitaonrails/FrankMD)是一个网页版的Markdown编辑器，笔记以普通文件的形式保存在服务器的目录中。

| 路径 | 用途 |
| --- | --- |
| `NOTES_PATH_HOST` → `/rails/notes` | Markdown笔记 |
| `IMAGES_PATH_HOST` → `/rails/images` | 可以浏览和插入的本地图片 |

## 使用方法

1. 复制`.env.example`为`.env`，设置两个目录，并生成密钥：

    ```sh
    cp .env.example .env
    echo "SECRET_KEY_BASE=$(openssl rand -hex 64)" >> .env
    ```

    记得删掉从示例复制过来的空行`SECRET_KEY_BASE=`。如果没有在`.env`中设置`UID`和`GID`，容器会以UID/GID 1000运行；请设为笔记目录所有者的值。

2. 创建外部网络并启动容器：

    ```sh
    docker network create traefik-net
    docker compose up -d
    ```

3. 把反向代理转发到`frankmd:80`。容器没有映射宿主机端口；如果只在本地使用，可以取消`ports`部分的注释（默认端口7591）。

## 注意事项

- 对外开放前，请在FrankMD前面加上身份验证，例如`traefik/dynamic.example/frankmd.yml`中使用的Authelia中间件。
- 可选功能通过`docker-compose.yml`中列出的环境变量配置：S3图片上传、YouTube和Google图片搜索、AI语法检查（Ollama、OpenRouter、Anthropic、Gemini或OpenAI），以及界面语言（`FRANKMD_LOCALE`）。留空即不启用。
- 容器的健康检查访问的是`/up`。
- 备份前先停止FrankMD，再复制笔记和图片目录。
