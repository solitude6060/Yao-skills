---
name: nchc-hpc
description: Use before running any command on an NCHC host (Nano5 H100/H200, Taiwania 2), writing or submitting a Slurm job there, moving data to or from it, or when its account is warned, logged out or locked.
argument-hint: "<host> <task>"
---

# NCHC HPC (Nano5, TWCC V100)

NCHC (國網中心) suspends accounts without warning for login-node misuse. Two administrator actions in 2026 followed
login-node misuse: a status-polling loop run by an agent, and a vLLM server on the login node (the account was locked,
then unlocked).
Rules with sources: [references/site-rules.md](references/site-rules.md). Incidents, failed jobs and job templates:
[references/incidents-and-templates.md](references/incidents-and-templates.md).

## 1. Account-holder gates (check first)

- **GPU hours are the project's money.** Run on NCHC only when the account holder approved that run. `salloc` and
  `srun` spend the same budget as `sbatch`.
- **Before `sbatch`, `srun` or `salloc`** (all three are billed jobs), have an additional agent review the exact job
  script, bound to the script's SHA-256; keep the review beside the job files. Fix accepted findings; submit only a script whose hash matches the approved review.
- **Allowance:** read the project's own record. `-t` limits one job's wall time only: subtract GPU-hours already used
  from the approved total, then compare the rest with GPUs × `-t` over running, pending and new jobs. Report measured hours before asking for more.
- **Login:** the account holder opens the SSH connection with a one-time password (a ControlMaster connection lets the
  agent reuse it). If it is closed, ask them to log in again. Never attempt the login yourself; three failures lock the
  account for 15 minutes.

## 2. The login node is not a compute node

Allowed: edit files, `sbatch`/`squeue`/`sacct`/`scancel` once each, short compiles, `git`, short `pip`/`conda` installs,
and model downloads: `ollama pull` through a temporary server bound to `127.0.0.1` (the default), stopped after the
pull (398 MB used 0.9 CPU s, measured 2026-12-02).

Never on the login node:

| Forbidden | Limit (administrator, 2026-12) | Do instead |
|---|---|---|
| Any job, inference, training, evaluation, data processing | over 15 **CPU** minutes is killed; threads count in parallel | `sbatch -p dev` (2 h) or `-p normal` (48 h) |
| Any server: vLLM, Ollama, Jupyter, TensorBoard, HTTP | a service reachable from any IP is killed | start it inside the job, bound to `127.0.0.1` (vLLM `--host 127.0.0.1`; Ollama `OLLAMA_HOST=127.0.0.1:<port>`) |
| More than 16 concurrent jobs, for tests or compiles (`make -j`, workers) | forbidden; enforcement not stated | compile or test in a `dev` job |
| Loops of `squeue`, `sacct`, `nvidia-smi`, `df`, `du`, `watch` | under 30 s apart for over 10 min is treated as an attack | one query, minutes apart; read the job's own log |

After a warning or logout, the account holder can run `qs` to see whether monitoring has flagged the account.

## 3. Choosing how to run

1. Tell the user the run spends project money (GPUs × hours × rate) and suggest a cheaper path first: a local GPU, a
   short `dev` check, fewer GPUs or a tighter `-t`.
2. Short check under 2 h → `sbatch -p dev`. For an agent, a batch job beats `salloc`: an allocation is billed until its
   shell exits, and an agent session cannot keep that shell.
3. If interactive work is unavoidable (an `salloc` shell stays on the login node; work starts only through `srun` or `ssh` to the allocated node, after checking `hostname`): `srun -A <PROJECT> -p dev --gpus-per-node=1 --ntasks=1 -t 00:30:00 <command>`,
   one command per allocation. The site warns that `srun`/`salloc` work is lost if the login node fails.
4. Long runs → `sbatch -p normal` with checkpoint-resume; `normal2` is H200.

## 4. Job script rules

- `-A <PROJECT>` on every job; `--gpus-per-node` 1–8 is required; at most 12 CPU cores per GPU (16 is rejected).
- Use a project Python environment by absolute path. System Python differs between compute nodes, and `conda activate`
  can fail in batch shells.
- Servers inside the job: port derived from `$SLURM_JOB_ID`, host `127.0.0.1`, explicit context length, and a guard
  that stops the job if the server reports no GPU (one job ran on CPU and produced nothing).
- Outputs to `/home` (backed up) and copied back with `rsync`; `/work` is unbacked and purged after 28 days unused.
  Never `touch` files to dodge the purge.
- Refuse to overwrite an earlier output directory; log `date -Is`, host, job ID and input hashes.
- Submit once; confirm with one `squeue --me`. Avoid announced maintenance windows.

## 5. Data transfer

The site's transfer node is `nano5.nchc.org.tw` port 2222 (sftp, rsync over ssh). Large transfers belong there, not on
the login node; it needs its own 2FA login. Delete remote data only after a sha256 comparison with the local copy.

## 6. V100 (TWCC container; Taiwania 2 retired)

NCHC lists Taiwania 2 as retired on 2026-08-31; its Slurm queues are historical. TWCC containers bill from creation to
deletion (86.1 NTD per V100-hour on the price page). The TWCC price page (fetched 2026-12-01) announces that the TWCC
platform is ending: confirm the service and endpoint and back up data before planning work there.

## 7. When an account is warned or locked

Stop all automated commands on that host. Record the administrator text, the process and the `date` time in the project
records and the reference file; fix the cause before the host is used again.
