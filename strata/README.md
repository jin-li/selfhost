# Strata (Qwen3.8-Flash-Next)

Upstream: [Niko1221/Strata](https://github.com/Niko1221/Strata). Runs the
125B-parameter Qwen3.8-Flash-Next MoE model locally via a custom llama.cpp/ggml
-derived engine (not a plain GGUF server — see `docs/HOW_IT_WORKS.md`
upstream). Needs an NVIDIA RTX 20/30/40/50-series GPU with 12+ GB VRAM.

A reproducible source build is the only option here (upstream publishes no
registry image). It pins an exact upstream commit by digest-verified tarball,
configured by `compose.build.yaml` for Blackwell/RTX 50 (`sm_120`) to keep
the build short. Adjust `CUDA_ARCHITECTURES` for a different supported GPU:

```sh
docker compose -f docker-compose.yml -f compose.build.yaml build strata
```

With NVIDIA Container Toolkit installed:

```sh
docker compose -f docker-compose.yml -f compose.cuda.yaml up -d
```

Without the toolkit, supply your own Compose override with the matching GPU
devices and driver-library mounts instead of `compose.cuda.yaml`. Those mounts
are host-specific and are not provided by the portable base.

Copy `.env.example` to `.env` and set the image tag, persistent data
directory, private bind address, model, and context length first. Port 18006
must remain private — never add a Traefik/Cloudflared route for it.

The first start downloads the chosen quant (~60-85 GB) into `$DATA_DIR` before
the server answers `/health`; subsequent starts reuse it. `LOW_RAM` is left on
`auto` deliberately: the container has no memory cgroup limit here, so
`/proc/meminfo` correctly reports the host's real RAM. If a memory cap is ever
added to the compose file, `LOW_RAM` must be set explicitly (`on`), since the
auto-detection would otherwise read the host's uncapped total instead of the
container's limit.

To share the GPU between this and other models on request, put
[model-swap](../model-swap/README.md) in front.

Serves one request at a time. Switching `STRATA_MODEL` to a quant not yet
installed re-runs setup on next start; set `REINSTALL=1` to change context/
vision/KV for an already-installed quant.

## Published images and Qwen4-35B-A3B

Upstream now publishes images at `ghcr.io/niko1221/strata:<version>-<flavor>`.
Use the `cuda13` flavor with NVIDIA driver 580 or newer and `cuda12` with
driver 575 to 579. From 0.2.26 they also serve Qwen4-35B-A3B
(`STRATA_FAMILY=qwen4-35b-a3b`, `STRATA_MODEL=Compact`, `Balanced`, or
`Ultra`; Compact fits a 16 GB card). Set `STRATA_IMAGE` to the pinned tag.
These images read the same `FAMILY`, `MODEL`, `CONTEXT`, and `VISION`
variables, and log a warning for `HOST`, `LOW_RAM`, and `REINSTALL`, which
they ignore. A host override should add:

- `API_KEY`, which the server always requires. The manifest's optional
  `STRATA_API_KEY` secret supplies it.
- `shm_size: 2g` and `stop_grace_period: 120s`, so `docker stop` lets the
  engine release its memory.
- `HF_ENDPOINT` where huggingface.co is unreachable, for example a mirror.
- `MODEL_PATH: ${STRATA_MODEL_PATH:-}` to serve model files that are already
  in the data volume (a folder or one `.gguf` file, as a path inside the
  container), for example a newer quantization than the one the image pins.
  Set `STRATA_MODEL_PATH` together with the matching family and model; empty,
  the image downloads its own files.

They keep their files under `/data/Strata-data` and `/data/state`, not in the
older `/data/models` layout.
