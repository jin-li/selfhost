# vLLM

[English](README.md) | 简体中文

[vLLM](https://docs.vllm.ai/)在NVIDIA显卡上运行大语言模型，并在8000端口提供兼容OpenAI的API。

## 前提

- NVIDIA显卡、驱动和[NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)（`runtime: nvidia`）。
- 外部网络`traefik-net`。

## 使用方法

1. 复制`.env.example`为`.env`，并设置：

    | 变量 | 含义 |
    | --- | --- |
    | `HF_TOKEN` | Hugging Face令牌，下载需要授权的模型时使用 |
    | `MODEL` | Hugging Face上的模型ID，例如`Qwen/Qwen2.5-Coder-14B-Instruct-AWQ` |
    | `MODEL_PARAMETERS` | 传给`vllm serve`的其他参数 |
    | `VLLM_API_KEY` | 客户端以Bearer令牌发送的密钥；不设置时默认为`dummy` |
    | `TZ` | 时区 |

2. 创建网络并启动服务。第一次启动时会下载模型：

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    docker compose logs -f vllm
    ```

3. 把反向代理转发到`vllm:8000`，并测试API：

    ```sh
    curl https://vllm.example.com/v1/models -H "Authorization: Bearer $VLLM_API_KEY"
    ```

    同一网络中的前端（例如[Open WebUI](../open-webui/README.md)）可以使用`http://vllm:8000/v1`。

## 注意事项

- 模型缓存在运行`docker compose`的用户的`~/.cache/huggingface`目录中。
- 示例参数是按在16 GB显存的显卡上运行14B的AWQ模型设置的：`--gpu-memory-utilization`限制vLLM占用的显存比例，`--kv-cache-dtype fp8`把KV缓存的大小减半，`--enforce-eager`关闭CUDA graph以节省显存，但速度会慢一些。换用其他模型或显卡时请调整这些参数，必要时加上`--max-model-len`。
- `ipc: host`为PyTorch提供足够的共享内存。

## 相关博客文章

这篇文章介绍了这个服务的部署和使用。文章中的配置可能是早期版本，以本目录中的文件为准。

- [本地运行大语言模型（二）：vLLM和Ollama的比较及部署Open WebUI前端](https://blog.jinli.io/p/本地运行大语言模型二vllm和ollama的比较及部署open-webui前端/)（[English](https://blog.jinli.io/en/p/local-large-language-model-2-comparison-of-vllm-and-ollama-and-deploy-open-webui-frontend/)）
