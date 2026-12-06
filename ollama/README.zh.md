# Ollama

[English](README.md) | 简体中文

[Ollama](https://ollama.com/)可以在本地下载和运行大语言模型，并在11434端口提供HTTP API。这个配置使用宿主机上的所有NVIDIA显卡。

| 路径 | 用途 |
| --- | --- |
| `OLLAMA_DATA_DIR` → `/root/.ollama` | 下载的模型和密钥 |
| `HUGGINGFACE_DOWNLOAD_DIR` → `/root/.huggingface` | 需要导入Ollama的GGUF文件 |

## 前提

- NVIDIA显卡、驱动和[NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)。如果只用CPU，请删掉`deploy`部分。
- 外部网络`traefik-net`。

## 使用方法

```sh
cp .env.example .env    # 设置OLLAMA_DATA_DIR、HUGGINGFACE_DOWNLOAD_DIR和TZ
docker network create traefik-net
docker compose up -d
docker exec -it ollama ollama pull <model>
curl http://localhost:11434/api/tags
```

`traefik-net`中的其他容器（例如[Open WebUI](../open-webui/README.md)）可以通过`http://ollama:11434`访问API。

## 注意事项

- Ollama没有身份验证。11434端口映射在宿主机的所有网络接口上，`OLLAMA_ORIGINS=*`允许来自任何网页的请求。请用防火墙限制访问，或者把端口绑定到`127.0.0.1`，或者在前面加一个带身份验证的代理。
- Compose文件把宿主机的`/usr/bin/curl`和`/lib64`挂载进容器，这样容器里可以运行`curl`。如果宿主机上没有这两个路径，或者容器里不需要`curl`，请删掉这两个挂载。
- `host.docker.internal`指向宿主机，容器可以通过它访问宿主机上运行的服务。

## 相关博客文章

这些文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [本地运行大语言模型（一）：使用ollama和LobeChat在本地或者服务器上部署](https://blog.jinli.io/p/本地运行大语言模型一使用ollama和lobechat在本地或者服务器上部署/)（[English](https://blog.jinli.io/en/p/local-large-language-model-1-deploy-on-local-or-server-with-ollama-and-lobechat/)）
- [本地运行大语言模型（二）：vLLM和Ollama的比较及部署Open WebUI前端](https://blog.jinli.io/p/本地运行大语言模型二vllm和ollama的比较及部署open-webui前端/)（[English](https://blog.jinli.io/en/p/local-large-language-model-2-comparison-of-vllm-and-ollama-and-deploy-open-webui-frontend/)）
- [为代理部署本地大语言模型：完整指南](https://blog.jinli.io/p/为代理部署本地大语言模型完整指南/)（[English](https://blog.jinli.io/en/p/deploying-local-llms-for-agent-use-a-comprehensive-guide/)）
