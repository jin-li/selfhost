# Model swap for one GPU

[llama-swap](https://github.com/mostlygeek/llama-swap) in front of several model
servers that each need most of the GPU. Clients use one address and name a model;
the proxy unloads the model on the GPU, loads the one asked for, and forwards the
request. Requests for other models wait their turn. After 10 idle minutes the GPU
is free.

The model servers run all the time as containers of their own, without a model
loaded. The proxy tells them to load and unload over HTTP, so it needs no access
to the Docker socket. A server fits if it has these calls:

| Call | Answer |
| --- | --- |
| `POST /load` | 200 once the model is loaded |
| `POST /unload` | 200 once it is unloaded, 409 while a request is running |
| `GET /health` | JSON with `"loaded"` or `"model_ready"` |

[Strata](../strata/README.md), [strata-qwen4](../strata-qwen4/README.md) and
[tts-qwen](../tts-qwen/README.md) (image `-ondemand2` or later) have them.
`gpu-model` is the script that llama-swap runs for each model.

## Set up

1. Create the network that the proxy and the model servers share:

   ```sh
   docker network create gpu-models
   ```

2. Give each model server an override that puts it on that network and removes its
   published port, so that no request can go around the proxy:

   ```yaml
   services:
     strata:
       ports: !reset []
       networks: [gpu-models]
   networks:
     gpu-models:
       external: true
   ```

3. Copy `config.example.yaml` to `config.yaml` and list your servers and models.
   Copy `.env.example` to `.env`.
4. Build and start the proxy:

   ```sh
   docker compose -f docker-compose.yml -f compose.build.yaml build
   docker compose up -d
   ```

`curl http://ADDRESS:18006/v1/models` lists the models, and the same address in a
browser shows which one is loaded.

## Notes

- **Privacy.** Without `apiKeys` in `config.yaml`, anyone who can reach the port can
  use the models, unload them and read the proxy's log. Keep the port private.
- **Changing `config.yaml`** takes effect after `docker restart model-swap`, which
  unloads the current model.
- **Two clients that use different models at the same time** make the proxy swap
  for almost every request. Each swap costs the load time, and a language model
  also reads its whole conversation again.
- **Paths that llama-swap does not know**, such as the voice list of tts-qwen, are
  under `/upstream/MODEL/`, for example `/upstream/qwen3-tts/v1/voices`.
- **A model that fails to load** gives the client a general error. The reason is in
  `docker logs model-swap`, in the lines that start with `[gpu-model`.
