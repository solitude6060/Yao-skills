# NCHC site rules with sources

Fetched 2026-12-01 unless stated. Rules change; re-read the official page before relying on a number.

## Login node (Nano5)

| Rule | Source |
|---|---|
| Do not run computation on the login node; the administrator kills jobs or locks the account depending on severity | Nano5 manual front page and 注意事項, https://man.twcc.ai/@AI-Pilot/manual , https://man.twcc.ai/CxQR2qnESZ-n_7vnCklX1g |
| Do not use `watch` or loops to query `squeue`; use `#SBATCH --mail-type=END,FAIL` or checkpoints instead | same pages |
| Over 15 CPU minutes, or a backend service reachable from any IP, is terminated without warning; do not run more than 16 jobs concurrently, for tests or compiles (enforcement for this item not stated; how jobs are counted not stated); longer tests and larger compiles go to the `dev` partition | Administrator reply to a user, 2026-12 (login banner text quoted in it) |
| Violations are not notified; the monitoring system logs the account out and suspends service. `qs` shows whether monitoring is tracking the account | same reply |
| A command repeated at intervals under 30 s for more than 10 min is treated as an attack and the session is terminated | Login page item 4 and an administrator notice of 2026-11-25; not found in the public manual |
| Login node uses: submit and manage jobs, access files, compile HPC applications, run debuggers | https://man.twcc.ai/iPIMu_XGQcCNNTRyJMAPmg |
| No `sudo apt install`; install Python packages with your own miniconda | Nano5 manual front page |
| Three failed logins lock the user for 15 minutes; SSH from Taiwan IP addresses only unless an exception is granted | https://man.twcc.ai/@AI-Pilot/ByTJJNVz1g , https://man.twcc.ai/iPIMu_XGQcCNNTRyJMAPmg |

The administrator cited iService terms article 14, paragraph 1, item 1 for the suspension. In the V8.0 terms as fetched on 2026-12-01
(2025-04-30, https://man.twcc.ai/@twccdocs/terms-terms-and-service-zh; a reviewer reported V9.0 at the same address on
the same day, history at https://man.twcc.ai/@preview-twccdocs/prior-terms-zh; re-check the version) article 14 is contract amendment; suspension is
article 11, paragraph 1 (use that may harm the centre's systems or other users). Article 4 forbids disrupting the
service. The citation is recorded as written.

## Partitions (Nano5 table dated 2026-07-01)

https://man.twcc.ai/aPiCU8VXS7SZgFJBOoSqBQ

| Partition | GPU | GPUs per project | Max hours per job |
|---|---|---|---|
| `dev` | H100 | 8 | 2 |
| `normal` | H100 | 16 | 48 |
| `normal2` | H200 | 16 | 48 |
| `4nodes` | H100 | 32 | 12 |

Per user: 2 running jobs; the fetched copy is flattened and shows the value once, consistent with a merged cell for all
four partitions (a third-party copy, http://wangup.caece.net/wangup-docs/hpc/nano5/overview/ , lists 2 for each). The
pending column reads `-`. Measured on Nano5 (2026-11): at most 12 CPU
cores per GPU (`CPU per node specification of 16 exceeds the limit (1 * 12)`).

## Commands

| Command | Note | Source |
|---|---|---|
| `sbatch` | recommended; `--account` required | https://man.twcc.ai/5ibTes2ZQkOg1vCY2tEr5Q |
| `srun`, `salloc` | interactive; the allocation stays billed until the `salloc` shell exits; work may be lost if the login node fails | same page, https://man.twcc.ai/m3awY_RDRY-RlbR6ahYutQ |
| `sacct` | the Nano5 page says the default window is the last 24 hours; Slurm's own documentation says it starts at midnight of the current day and changes with options. For allowance accounting pass `-S`/`-E` or job IDs | same page, https://slurm.schedmd.com/sacct.html |
| `wallet [PROJECT_ID]` | project balance; must be positive to submit. Did not run in a non-interactive session (2026-11-24) | https://man.twcc.ai/VWGikJfRQ5KjT-DOKQu21g |

## Transfer node

`nano5.nchc.org.tw` port 2222 (or 140.110.148.5:2222): sftp, scp and rsync over ssh, with the same 2FA prompt. All
Taiwan IP addresses may use it. https://man.twcc.ai/Yg_dk6n2T_-Y2Pmx3fXzAA

## Storage

HFS storage notice (https://iservice.nchc.org.tw/nchc_service/nchc_service_qa.php?target=129) and policy page
(https://man.twcc.ai/@twccdocs/terms-hfs-storage-mngmt-policies-zh):

| Area | Backup | Purge | Use |
|---|---|---|---|
| `/home` | yes (system level, no per-file guarantee) | none | code, scripts, long-lived small files |
| `/work` | none | files or directories unused for 28 days | job inputs, intermediate and output data |
| `/project` | yes | none | data shared by a project |

- Changing access times (`touch` or scripts) to dodge the purge is forbidden; repeated violation can suspend access.
- `/tmp` on login and transfer nodes is cleaned at irregular times.
- No private data unrelated to computation or research.
- Large outputs and checkpoints belong in `/work` (the notice's intended use); copy them back before the 28-day purge.
- Quotas measured on Nano5 (2026-11-24): `/home` 100 GB, `/work` 100 GB. The TWCC price page states
  a 1,536 GB `/work` allowance for NSTC projects; whether that applies to Nano5 is not verified.

## Terms (iService V8.0 as fetched)

Article 4 forbids fee evasion, mining, disrupting the service; for NSTC-funded projects, commercial use. Article 1,
item 4: no login for 6 months triggers a suspension notice. Article 13: after termination, data may be deleted after
30 days.

## Taiwania 2 (retired) and TWCC

- NCHC lists Taiwania 2 as retired on 2026-08-31 (https://www.nchc.org.tw/Page?itemid=2). The queue facts below are
  historical.

- TWCC container billing: per second, 86.10 NTD per hour for one V100 (`c.super`, 4 CPU, 90 GB). Containers bill until
  deleted. https://man.twcc.ai/@twccdocs/SJWlN3YDr
- The same page carries a notice that the TWCC platform service is ending and users should back up data and move
  resources. End date not read.
- Taiwania 2 Slurm jobs: 1 GPU : 4 CPU : 90 GB memory; `gtest` is the test queue; `gp1d`, `gp2d`, `gp4d` run up to 1, 2
  and 4 days. https://man.twcc.ai/@twccdocs/howto-twnia2-run-parallel-job-container-en
- The login node of Taiwania 2 has the same role list as Nano5 (submit, files, compile, debug).
  https://man.twcc.ai/@twccdocs/guide-twnia2-prerequisite-for-connection-zh

## vLLM bind address

The vLLM quickstart states that `vllm serve` listens on `localhost:8000` by default; other vLLM pages and older releases
differ. Pass `--host 127.0.0.1` explicitly and check the address in the server log. Ollama takes the address from
`OLLAMA_HOST=127.0.0.1:<port>` and has no `--host` flag; its default bind is `127.0.0.1:11434`
(https://docs.ollama.com/faq). Measured 2026-12-02 with Ollama 0.32.9: a temporary server for `ollama pull` listened on
127.0.0.1 only (`ss -ltnp`), and a 398 MB pull used 0.87 CPU s in the server and 0.04 CPU s in the client, far below
the 15 CPU-minute limit.
