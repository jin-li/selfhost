# Ollama

English | [简体中文](README.zh.md)

[Ollama](https://ollama.com/) downloads and runs large language models locally
and serves them through an HTTP API on port 11434. This stack uses all NVIDIA
GPUs on the host.

| Path | Purpose |
| --- | --- |
| `OLLAMA_DATA_DIR` → `/root/.ollama` | Downloaded models and keys |
| `HUGGINGFACE_DOWNLOAD_DIR` → `/root/.huggingface` | GGUF files to import into Ollama |

## Requirements

- An NVIDIA GPU with the driver and the
  [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).
  For CPU-only use, remove the `deploy` section.
- The external `traefik-net` network.

## Usage

```sh
cp .env.example .env    # set OLLAMA_DATA_DIR, HUGGINGFACE_DOWNLOAD_DIR, TZ
docker network create traefik-net
docker compose up -d
docker exec -it ollama ollama pull <model>
curl http://localhost:11434/api/tags
```

Other containers on `traefik-net`, such as [Open WebUI](../open-webui/README.md),
can reach the API at `http://ollama:11434`.

## Notes

- Ollama has no authentication. Port 11434 is published on all host
  interfaces and `OLLAMA_ORIGINS=*` accepts requests from any browser origin.
  Restrict access with a firewall, bind the port to `127.0.0.1`, or put an
  authenticating proxy in front of it.
- The Compose file mounts the host's `/usr/bin/curl` and `/lib64` into the
  container so that `curl` can run inside it. Remove these two mounts if your
  host does not have those paths or you do not need `curl` in the container.
- `host.docker.internal` resolves to the host, so the container can reach
  services running on the host.

## Related blog posts

These posts describe how this service is deployed and used. Their
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Local Large Language Model (1): Deploy on Local or Server with ollama and LobeChat](https://blog.jinli.io/en/p/local-large-language-model-1-deploy-on-local-or-server-with-ollama-and-lobechat/) ([中文](https://blog.jinli.io/p/本地运行大语言模型一使用ollama和lobechat在本地或者服务器上部署/))
- [Local Large Language Model (2): Comparison of vLLM and Ollama and Deploy Open WebUI Frontend](https://blog.jinli.io/en/p/local-large-language-model-2-comparison-of-vllm-and-ollama-and-deploy-open-webui-frontend/) ([中文](https://blog.jinli.io/p/本地运行大语言模型二vllm和ollama的比较及部署open-webui前端/))
- [Deploying Local LLMs for Agent Use: A Comprehensive Guide](https://blog.jinli.io/en/p/deploying-local-llms-for-agent-use-a-comprehensive-guide/) ([中文](https://blog.jinli.io/p/为代理部署本地大语言模型完整指南/))
