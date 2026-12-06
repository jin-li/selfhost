# LiteLLM

[English](README.md) | 简体中文

[LiteLLM](https://docs.litellm.ai/docs/simple_proxy)是一个代理，把多种模型后端统一成一个用密钥保护、兼容OpenAI的API。这个配置把它放在没有身份验证的[Ollama](../ollama/README.md)前面，这样就可以通过反向代理对外提供模型。

| 路径 | 用途 |
| --- | --- |
| `config.yaml` → `/app/config.yaml` | 模型列表和代理设置（只读） |

## 使用方法

```sh
cp .env.example .env                  # 设置LITELLM_MASTER_KEY和TZ
cp config.example.yaml config.yaml    # 列出要提供的模型
docker network create traefik-net
docker compose up -d
```

把反向代理转发到`litellm:4000`。容器没有映射宿主机端口。客户端把`https://<你的域名>/v1`作为OpenAI的base URL，把主密钥作为API密钥：

```sh
curl https://<你的域名>/v1/models -H "Authorization: Bearer $LITELLM_MASTER_KEY"
```

`model_list`中的每一项把对外的`model_name`对应到一个后端模型。对于同一网络中的Ollama，使用`model: ollama/<名称>`和`api_base: http://ollama:11434`。修改`config.yaml`后需要重新创建容器。

## 注意事项

- 主密钥要用以`sk-`开头的长随机字符串，例如`sk-$(openssl rand -hex 24)`。拿到密钥的人可以使用所有模型。
- 没有数据库时，主密钥是唯一的密钥。虚拟密钥、预算和管理界面需要通过`DATABASE_URL`配置PostgreSQL数据库。
- `config.yaml`和`.env`不会被Git跟踪。
