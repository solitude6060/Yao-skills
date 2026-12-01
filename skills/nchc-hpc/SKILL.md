---
name: nchc-hpc
description: Use before running any command on an NCHC host (Nano5 H100/H200) or creating a TWCC V100 container, writing or submitting a Slurm job there, moving data to or from it, or when its account is warned, logged out or locked.
argument-hint: "<host> <task>"
---

# NCHC HPC (Nano5, TWCC V100)

NCHC (國網中心) suspends accounts without warning for login-node misuse; in 2026 an agent's status-polling loop and a
vLLM server on the login node both drew administrator action (one account was locked, then unlocked). Rules with sources: [references/site-rules.md](references/site-rules.md). Incidents, failed jobs and
job templates: [references/incidents-and-templates.md](references/incidents-and-templates.md).

## 1. Account-holder gates (check first)

- **GPU hours are the project's money.** Run on NCHC only when the account holder approved that run. `salloc` and
  `srun` spend the same budget as `sbatch`.
- **Before `sbatch`, `srun` or `salloc`**, have an additional agent review the exact submit command (every option,
  including command-line overrides) and the script it runs, bound to their SHA-256; keep the review beside the job
  files. Fix accepted findings; submit only the approved command and script.
- **Allowance:** read the project's own record. Remaining = approved − GPU-hours already used (`sacct` with explicit
  `-S`/`-E` or job IDs). Compare it with: running jobs × their unused time limit, plus pending and new jobs × full
  `-t`, each multiplied by allocated GPUs. Report measured hours before asking for more.
- **Login:** the account holder opens the SSH connection with a one-time password (ControlMaster). Run
  `ssh -O check <host>` before any command; if it fails, stop and ask the holder. Never attempt the login yourself:
  three failures lock the account for 15 minutes.

## 2. The login node is not a compute node

Allowed: edit files, `sbatch`/`squeue`/`sacct`/`scancel` once each, short compiles, `git`, short `pip`/`conda` installs,
and `ollama pull` through a temporary server started with `OLLAMA_HOST=127.0.0.1:<port>` set explicitly, its listen
address checked with `ss -ltn`, and stopped on any exit (398 MB used 0.9 CPU s, measured 2026-12-02).

Never on the login node:

| Forbidden | Limit (administrator, 2026-12) | Do instead |
|---|---|---|
| Any job, inference, training, evaluation, data processing | over 15 **CPU** minutes is killed; threads count in parallel | `sbatch -p dev` (2 h) or `-p normal` (48 h) |
| A server reachable from other hosts (vLLM, Jupyter, TensorBoard, HTTP, `0.0.0.0`) | a service reachable from any IP is killed | start it inside the job, bound to `127.0.0.1` |
| More than 16 concurrent jobs, for tests or compiles (`make -j`, workers) | forbidden; enforcement not stated | compile or test in a `dev` job |
| Loops of `squeue`, `sacct`, `nvidia-smi`, `df`, `du`, `watch` | under 30 s apart for over 10 min is treated as an attack | one query, minutes apart; read the job's own log |

After a warning or logout, the account holder can run `qs` to see whether monitoring has flagged the account.

## 3. Choosing how to run

1. Tell the user the run spends project money (GPUs × hours × rate) and suggest a cheaper path first: a local GPU, a
   short `dev` check, fewer GPUs or a tighter `-t`.
2. Short check under 2 h → `sbatch -p dev`. Prefer batch jobs: `salloc` bills until its shell exits.
3. Interactive work only through `srun` running a reviewed script (template in the reference). An `salloc` shell stays
   on the login node; start work there only with `srun`. Login-node failure loses `srun`/`salloc` work.
4. Long runs → `sbatch -p normal` with checkpoint-resume; `normal2` is H200.

## 4. Job script rules

- `-A <PROJECT>` on every job; `--gpus-per-node` 1–8 is required; at most 12 CPU cores per GPU (16 is rejected).
- Submit from the project directory; `cd` to an absolute path and stop if it fails. Use the project Python by absolute
  path (system Python differs between nodes; `conda activate` can fail in batch shells).
- Servers inside the job: port from `$SLURM_JOB_ID`, host `127.0.0.1`, explicit context length. After the model loads,
  confirm it runs on the GPU (`ollama ps` shows `GPU` under `PROCESSOR`, or the server log shows `library=CUDA`);
  otherwise stop the job.
- Code, logs and small results in `/home` (backed up, 100 GB); large outputs and checkpoints in `/work` (unbacked,
  purged after 28 days unused), copied back before the purge. Never `touch` files to dodge it.
- Create each run directory with `mkdir` (fails if it exists); log `date -Is`, host, job ID and input hashes.
- Submit once; confirm with one `squeue --me`; avoid maintenance windows.

## 5. Data transfer

The transfer node is `nano5.nchc.org.tw` port 2222 (sftp, rsync over ssh), with its own 2FA login; pass `-p 2222`
explicitly. Delete remote data only after a sha256 match with the local copy.

## 6. V100 (TWCC container; Taiwania 2 retired)

Taiwania 2 retired on 2026-08-31; its Slurm queues are historical. A TWCC container bills from creation to deletion
(86.1 NTD per V100-hour). Before creating one, state the rate and planned lifetime and offer cheaper options; plan the
backup and delete it when done, then confirm deletion. TWCC announces its platform is ending: confirm the service first.

## 7. When an account is warned or locked

Stop all automated commands on that host. Keep the administrator text and process details in private records;
shared files get only a summary without account names, project codes, paths or e-mails. Fix the cause before the host
is used again.
