# Strata (Qwen4-35B-A3B)

Serves Qwen4-35B-A3B from the published
[Strata](https://github.com/Niko1221/Strata) image, next to the
[Qwen3.8-Flash-Next container](../strata/README.md). It starts without loading the
model and publishes no port: [model-swap](../model-swap/README.md) loads it on
request and forwards to it. `Compact` fits a 16 GB card.

Create the `gpu-models` network, copy `.env.example` to `.env`, then run:

```sh
docker compose -f docker-compose.yml -f compose.cuda.yaml up -d
```

That override needs the NVIDIA Container Toolkit. Without it, supply your own with
the GPU devices and driver libraries.

- **Model files.** The first start downloads them into `$DATA_DIR`.
- **Window.** The model is trained for up to 1,048,576 tokens. A longer window takes
  more RAM and leaves less of the model in graphics memory; measure before raising it.
- **On demand.** `run-defaults.json` makes the server start empty and unload after
  10 idle minutes, in case the proxy does not do it.
- **No API key.** Only containers on `gpu-models` can reach the server. Set a key
  before publishing a port.
