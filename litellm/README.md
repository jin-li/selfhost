# LiteLLM

English | [简体中文](README.zh.md)

[LiteLLM](https://docs.litellm.ai/docs/simple_proxy) is a proxy that serves
many model backends through one OpenAI-compatible API protected by a key.
This stack puts it in front of [Ollama](../ollama/README.md), which has no
authentication of its own, so the models can be exposed through a reverse
proxy.

| Path | Purpose |
| --- | --- |
| `config.yaml` → `/app/config.yaml` | Model list and proxy settings (read-only) |

## Usage

```sh
cp .env.example .env                  # set LITELLM_MASTER_KEY and TZ
cp config.example.yaml config.yaml    # list the models to serve
docker network create traefik-net
docker compose up -d
```

Route the reverse proxy to `litellm:4000`. No host port is published.
Clients use `https://<your-domain>/v1` as an OpenAI base URL and the master
key as the API key:

```sh
curl https://<your-domain>/v1/models -H "Authorization: Bearer $LITELLM_MASTER_KEY"
```

Each `model_list` entry maps a public `model_name` to a backend model. For
Ollama on the same network, use `model: ollama/<name>` with
`api_base: http://ollama:11434`. Recreate the container after editing
`config.yaml`.

## Notes

- Use a long random master key that starts with `sk-`, for example
  `sk-$(openssl rand -hex 24)`. Anyone with the key can use every model.
- Without a database, the master key is the only key. Virtual keys, budgets,
  and the admin UI need a PostgreSQL database set through `DATABASE_URL`.
- `config.yaml` and `.env` are ignored by Git.
