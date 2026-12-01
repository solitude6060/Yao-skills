# Incidents, failed jobs and job templates

## Account incidents (Nano5)

| Date | Observation | Consequence | Rule now |
|---|---|---|---|
| 2026-11-24 evening | An agent ran `until squeue ...; do sleep 15; done` style loops on the login node (15–20 s interval, one about 17 min) | Administrator e-mail to the account owner; the shared SSH connection was closed | No polling; single queries minutes apart |
| 2026-12 (reply date) | A vLLM inference engine ran on the login node | Monitoring blacklisted the account, logged it out and suspended service without notice; unlocked after the account holder contacted the administrator | No process over 15 CPU minutes, no externally reachable server, at most 16 concurrent jobs on the login node |

## Failed jobs and their fixes

| Observation | Cause | Fix |
|---|---|---|
| Job `OUT_OF_MEMORY` with an Ollama server | Ollama 0.40.x default context 262,144 on H100 with 16 parallel requests | set `OLLAMA_CONTEXT_LENGTH` |
| Job produced no rows; server log `library=cpu` | cause not determined | guard: stop the job unless the server log shows `library=CUDA` |
| `sbatch` rejected | `--cpus-per-task=16` exceeds 12 per GPU | 12 |
| `ModuleNotFoundError`, `capture_output` error | system Python differs between nodes (3.6 on some) | project environment by absolute path |
| `GGML_ASSERT(rc == 0)` loading a sixth model in one Ollama server | cause not determined | `OLLAMA_MAX_LOADED_MODELS=1` |
| `tar --zstd` unsupported | old tar | `zstd -dc f.tar.zst \| tar -xf -` |
| Job hit `TIMEOUT` | `-t` (one job's wall-time limit) was reached | resumable runner; read rows completed before resubmitting |

## Batch template (single H100)

```bash
#!/bin/bash
#SBATCH -A <PROJECT>
#SBATCH -p normal                 # dev for checks under 2 h
#SBATCH -N 1
#SBATCH --gpus-per-node=1
#SBATCH --cpus-per-task=12
#SBATCH --mem=64G
#SBATCH -t 09:00:00               # one job's wall-time limit; check the allowance separately
#SBATCH -J <name>
#SBATCH -o /home/<user>/<project>/logs/<name>_%j.out   # absolute; before sbatch: mkdir -p and test -w that directory
set -uo pipefail
cd /home/<user>/<project> || exit 1
date -Is; hostname
OUT=/work/<user>/<project>/results/<run>_$SLURM_JOB_ID   # large outputs on /work; copy back before the purge
mkdir -p "$(dirname "$OUT")" && mkdir "$OUT" || { echo "cannot create new $OUT; stopping"; exit 1; }
PORT=$((11939 + SLURM_JOB_ID % 50))
# server inside the job, loopback only (Ollama: OLLAMA_HOST=127.0.0.1:$PORT ollama serve)
<server> --host 127.0.0.1 --port $PORT > logs/serve_$SLURM_JOB_ID.log 2>&1 & SP=$!
trap 'kill $SP 2>/dev/null' EXIT
ready=0
for i in $(seq 90); do
  kill -0 $SP 2>/dev/null || { echo "server exited"; exit 1; }
  curl -sf -m 2 http://127.0.0.1:$PORT/<ready endpoint> >/dev/null && { ready=1; break; }; sleep 2
done
[ $ready = 1 ] || { echo "server not ready"; exit 1; }
<load the target model once>
# Ollama: OLLAMA_HOST=127.0.0.1:$PORT ollama ps | awk -v m="<model:tag>" '$1==m' | grep -q GPU
<check that the loaded model runs on the GPU> || { echo "model not on GPU; stopping"; exit 1; }
/home/<user>/<project>/env/bin/python <runner> --url http://127.0.0.1:$PORT --out "$OUT"
rc=$?; date -Is; exit $rc
```

The wait loop runs on the compute node against a local port, so it is not login-node polling.

## Short interactive check (dev)

```bash
# review this exact line and check.sh (SHA-256) before running it
srun -A <PROJECT> -p dev --gpus-per-node=1 --ntasks=1 -t 00:30:00 /home/<user>/<project>/check.sh
```

One reviewed script per allocation; the allocation ends when the script ends. Inside an `salloc` allocation, run the
same reviewed script with `srun`; never run it in the `salloc` shell itself (that shell is on the login node).

## Model download on the login node (Ollama)

```bash
( # subshell: the server stops when the pull ends, fails or is interrupted
  export OLLAMA_HOST=127.0.0.1:<port> OLLAMA_MODELS=/work/<user>/<project>/models
  <ollama>/bin/ollama serve > pull_serve.log 2>&1 & SP=$!
  trap 'kill $SP 2>/dev/null' EXIT INT TERM
  sleep 3
  ss -ltnp | grep -q "127.0.0.1:<port> .*pid=$SP," || { echo "not listening on loopback; stopping"; exit 1; }
  <ollama>/bin/ollama pull <model:tag>
)
```

## Offline job environment

Point every cache inside the project area and run offline: `UV_CACHE_DIR`, `UV_PROJECT_ENVIRONMENT`, `UV_OFFLINE=1`,
`HF_HOME`, `HF_HUB_OFFLINE=1`, `TRANSFORMERS_OFFLINE=1`, `TORCH_HOME`, `HOME`, `TMPDIR`, `XDG_CACHE_HOME`,
`TRITON_CACHE_DIR`, `TORCHINDUCTOR_CACHE_DIR`, `CUDA_CACHE_PATH`. Check input checkpoints with `sha256sum -c` before
the first step.
