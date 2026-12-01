# Incidents, failed jobs and job templates

## Account incidents (Nano5)

| Date | Observation | Consequence | Rule now |
|---|---|---|---|
| 2026-11-24 evening | An agent ran `until squeue ...; do sleep 15; done` style loops on the login node (15–20 s interval, one about 17 min) | Administrator e-mail to the account owner; the shared SSH connection was closed | No polling; single queries minutes apart |
| 2026-12 (reply date) | A vLLM inference engine ran on the login node | Monitoring blacklisted the account, logged it out and suspended service without notice; unlocked after the account holder contacted the administrator | No process over 15 CPU minutes, no server, at most 16 processes on the login node |

## Failed jobs and their fixes

| Observation | Cause | Fix |
|---|---|---|
| Job `OUT_OF_MEMORY` with an Ollama server | Ollama 0.40.x default context 262,144 on H100 with 16 parallel requests | set `OLLAMA_CONTEXT_LENGTH` |
| Job produced no rows; server log `library=cpu` | cause not determined | guard: stop the job unless the server log shows `library=CUDA` |
| `sbatch` rejected | `--cpus-per-task=16` exceeds 12 per GPU | 12 |
| `ModuleNotFoundError`, `capture_output` error | system Python differs between nodes (3.6 on some) | project environment by absolute path |
| `GGML_ASSERT(rc == 0)` loading a sixth model in one Ollama server | cause not determined | `OLLAMA_MAX_LOADED_MODELS=1` |
| `tar --zstd` unsupported | old tar | `zstd -dc f.tar.zst | tar -xf -` |
| Job hit `TIMEOUT` | `-t` enforced the allowance | resumable runner; read rows completed before resubmitting |

## Batch template (single H100)

```bash
#!/bin/bash
#SBATCH -A <PROJECT>
#SBATCH -p normal                 # dev for checks under 2 h
#SBATCH -N 1
#SBATCH --gpus-per-node=1
#SBATCH --cpus-per-task=12
#SBATCH --mem=64G
#SBATCH -t 09:00:00               # enforces the allowance
#SBATCH -J <name>
#SBATCH -o logs/<name>_%j.out
set -uo pipefail
cd ~/<project>; date -Is; hostname
OUT=results/<run>; mkdir -p "$OUT"
[ -z "$(ls -A "$OUT")" ] || { echo "output exists: $OUT; stopping"; exit 1; }
PORT=$((11939 + SLURM_JOB_ID % 50))
# server inside the job, loopback only (Ollama: OLLAMA_HOST=127.0.0.1:$PORT ollama serve)
<server> --host 127.0.0.1 --port $PORT > logs/serve_$SLURM_JOB_ID.log 2>&1 & SP=$!
ready=0
for i in $(seq 90); do
  kill -0 $SP 2>/dev/null || { echo "server exited"; exit 1; }
  curl -sf -m 2 http://127.0.0.1:$PORT/<ready endpoint> >/dev/null && { ready=1; break; }; sleep 2
done
[ $ready = 1 ] || { echo "server not ready"; kill $SP; exit 1; }
<gpu check on the server log or nvidia-smi once> || { kill $SP; exit 1; }
env/bin/python <runner> --url http://127.0.0.1:$PORT --out "$OUT"
rc=$?; kill $SP; date -Is; exit $rc
```

The wait loop runs on the compute node against a local port, so it is not login-node polling.

## Short interactive check (dev)

```bash
srun -A <PROJECT> -p dev --gpus-per-node=1 --ntasks=1 -t 00:30:00 \
  ~/<project>/env/bin/python check.py
```

One command per allocation; the allocation ends when the command ends.

## Offline job environment

Point every cache inside the project area and run offline: `UV_CACHE_DIR`, `UV_PROJECT_ENVIRONMENT`, `UV_OFFLINE=1`,
`HF_HOME`, `HF_HUB_OFFLINE=1`, `TRANSFORMERS_OFFLINE=1`, `TORCH_HOME`, `HOME`, `TMPDIR`, `XDG_CACHE_HOME`,
`TRITON_CACHE_DIR`, `TORCHINDUCTOR_CACHE_DIR`, `CUDA_CACHE_PATH`. Check input checkpoints with `sha256sum -c` before
the first step.
