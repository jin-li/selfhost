# vLLM

English | [简体中文](README.zh.md)

[vLLM](https://docs.vllm.ai/) serves large language models on NVIDIA GPUs
through an OpenAI-compatible API on port 8000.

## Requirements

- An NVIDIA GPU with the driver and the
  [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
  (`runtime: nvidia`).
- The external `traefik-net` network.

## Usage

1. Copy `.env.example` to `.env` and set:

    | Variable | Meaning |
    | --- | --- |
    | `HF_TOKEN` | Hugging Face token, needed for gated models |
    | `MODEL` | Hugging Face model ID, for example `Qwen/Qwen2.5-Coder-14B-Instruct-AWQ` |
    | `MODEL_PARAMETERS` | Extra `vllm serve` arguments |
    | `VLLM_API_KEY` | Key that clients send as a bearer token; defaults to `dummy` if unset |
    | `TZ` | Time zone |

2. Create the network and start the server. The first start downloads the
   model:

    ```sh
    cp .env.example .env
    docker network create traefik-net
    docker compose up -d
    docker compose logs -f vllm
    ```

3. Route the reverse proxy to `vllm:8000` and test the API:

    ```sh
    curl https://vllm.example.com/v1/models -H "Authorization: Bearer $VLLM_API_KEY"
    ```

    Frontends such as [Open WebUI](../open-webui/README.md) can use
    `http://vllm:8000/v1` on the same network.

## Notes

- Models are cached in `~/.cache/huggingface` of the user who runs
  `docker compose`.
- The example parameters are set for a 14B AWQ model on a 16 GB GPU:
  `--gpu-memory-utilization` limits the share of GPU memory vLLM takes,
  `--kv-cache-dtype fp8` halves the KV cache size, and `--enforce-eager`
  disables CUDA graphs to save memory at some cost in speed. Adjust them,
  and add `--max-model-len` if needed, for other models and GPUs.
- `ipc: host` gives PyTorch enough shared memory.

## Related blog posts

This post describes how this service is deployed and used. Its
configuration may be an earlier version; the files in this directory are the
maintained version.

- [Local Large Language Model (2): Comparison of vLLM and Ollama and Deploy Open WebUI Frontend](https://blog.jinli.io/en/p/local-large-language-model-2-comparison-of-vllm-and-ollama-and-deploy-open-webui-frontend/) ([中文](https://blog.jinli.io/p/本地运行大语言模型二vllm和ollama的比较及部署open-webui前端/))
