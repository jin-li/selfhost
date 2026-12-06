# Open WebUI

[English](README.md) | 简体中文

[Open WebUI](https://openwebui.com/)是一个网页版的大语言模型聊天界面，可以连接Ollama，也可以连接[vLLM](../vllm/README.md)或在线服务商等兼容OpenAI的API。

| 路径 | 用途 |
| --- | --- |
| `DATA_DIR` → `/app/backend/data` | SQLite数据库、上传的文件和向量数据 |

## 使用方法

```sh
cp .env.example .env    # 设置DATA_DIR和TZ
docker network create traefik-net
docker compose up -d
```

把反向代理转发到`open-webui:8080`。容器没有映射宿主机端口。部署后请马上注册第一个账户，第一个注册的用户会成为管理员。

两个内置连接默认都是关闭的（`ENABLE_OLLAMA_API=false`、`ENABLE_OPENAI_API=false`）。可以在“管理员面板”→“设置”→“外部连接”中添加后端，例如带vLLM API密钥的`http://vllm:8000/v1`，或者同一网络中[Ollama](../ollama/README.md)的`http://ollama:11434`。

## 注意事项

- Open WebUI的许多环境变量（包括上面两个）只设置初始值。第一次启动后，以管理员设置中保存的值为准。
- 备份`DATA_DIR`前先停止Open WebUI。

## 相关博客文章

这篇文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [本地运行大语言模型（二）：vLLM和Ollama的比较及部署Open WebUI前端](https://blog.jinli.io/p/本地运行大语言模型二vllm和ollama的比较及部署open-webui前端/)（[English](https://blog.jinli.io/en/p/local-large-language-model-2-comparison-of-vllm-and-ollama-and-deploy-open-webui-frontend/)）
