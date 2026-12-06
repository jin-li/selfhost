# SearXNG

[English](README.md) | 简体中文

[SearXNG](https://docs.searxng.org/)是一个元搜索引擎，它向多个搜索服务查询并合并结果，不跟踪用户。

| 路径 | 用途 |
| --- | --- |
| `searxng/` → `/etc/searxng`（只读） | `settings.yml`，需要自己创建 |
| `searxng_data/` → `/var/cache/searxng` | 缓存 |

## 使用方法

1. 创建`searxng/settings.yml`（在新克隆的仓库中先运行`mkdir -p searxng`）。下面是一个保留上游默认值的最小配置：

    ```yaml
    use_default_settings: true
    server:
      secret_key: "替换为 openssl rand -hex 32 的输出"
      limiter: false
    ```

    完整的配置项见上游的[设置文档](https://docs.searxng.org/admin/settings/index.html)。仓库的`.gitignore`已经排除了这个文件。

2. 复制`.env.example`为`.env`，把`SEARXNG_HOSTNAME`设为公开的主机名，它会用来生成`SEARXNG_BASE_URL`。`CACHE_PATH`和`SETTINGS_FILE`是给外部部署工具用的，这个Compose文件不读取它们。

3. 创建外部网络并启动容器：

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    ```

4. 把反向代理转发到`searxng:8080`。

## 注意事项

- 如果要把SearXNG作为其他工具的搜索后端（例如Open WebUI的网页搜索），需要在`settings.yml`中开启JSON格式：

    ```yaml
    search:
      formats:
        - html
        - json
    ```

- 限流功能（limiter）需要Valkey或Redis服务器，这个配置中没有。添加之后再开启。
- 容器日志限制为1 MB。
