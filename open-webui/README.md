# Open WebUI

English | [简体中文](README.zh.md)

[Open WebUI](https://openwebui.com/) is a browser chat interface for large
language models. It connects to Ollama and to OpenAI-compatible APIs such as
[vLLM](../vllm/README.md) or a hosted provider.

| Path | Purpose |
| --- | --- |
| `DATA_DIR` → `/app/backend/data` | SQLite database, uploads, and vector data |

## Usage

```sh
cp .env.example .env    # set DATA_DIR and TZ
docker network create traefik-net
docker compose up -d
```

Route the reverse proxy to `open-webui:8080`. No host port is published.
Create the first account right after deploying: the first user becomes the
administrator.

Both built-in connections start disabled (`ENABLE_OLLAMA_API=false`,
`ENABLE_OPENAI_API=false`). Add backends under Admin Panel → Settings →
Connections, for example `http://vllm:8000/v1` with the vLLM API key, or
`http://ollama:11434` for [Ollama](../ollama/README.md) on the same network.

## Notes

- Many Open WebUI environment variables, including the two above, only set
  the initial value. After the first start, the values saved in the admin
  settings take precedence.
- Stop Open WebUI before copying `DATA_DIR` for a backup.

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Local Large Language Model (2): Comparison of vLLM and Ollama and Deploy Open WebUI Frontend](https://blog.jinli.io/en/p/local-large-language-model-2-comparison-of-vllm-and-ollama-and-deploy-open-webui-frontend/) ([中文](https://blog.jinli.io/p/本地运行大语言模型二vllm和ollama的比较及部署open-webui前端/))
