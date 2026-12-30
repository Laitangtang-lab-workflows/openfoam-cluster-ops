# SLURM scheduling pitfalls (12 confirmed + 1 resubmission defense; battle-tested 2026-10 and 2026-12 batches)

## 1. --hint=compute not supported

**Symptom**: `sbatch: error: unrecognized --hint argument "compute"` (older SLURM or a build with it stripped).

**Fix**: physical-core pinning is carried by `mpirun --bind-to core:overload-allowed` + `OMP_NUM_THREADS=1`. `overload-allowed` still pins to physical cores on healthy nodes and relaxes on crowded ones.

## 2. scontrol update refused for running jobs

**Symptom**: `scontrol update JobID=xxx TimeLimit=200:00:00` → `Access/permission denied`.

**Fix**: the time limit of a running job cannot be changed. Give `-t` enough headroom at design time (check the partition limit: `sinfo -p <partition> -o %l`). After a timeout kill and resubmission — **a true resume skips decomposePar** (if processor0 exists, don't decompose; `startFrom latestTime` resumes from the newest processor time and progress is preserved); `decomposePar -force` wipes and re-decomposes, and **with no intermediate time dir at the case root that means a restart from 0 and lost progress** (not a resume!). The default for resubmission is the resume variant (`scripts/sbatch_resume_template.sh`, conditional decompose skip).

## 3. Array-job concurrent extraction races

**Symptom**: 27 array tasks start simultaneously, each running `tar xzf bundle.tar.gz` → partial write conflicts (`Cannot open: File exists` / `Cannot write: No such file`) → tasks FAILED.

**Fix**: **pre-extract once on the login node** (`ssh <cluster> "tar xzf ... -C dir/"`); the `if [ ! -d _shared ]; then tar xzf; fi` inside sbatch is only a fallback.

## 4. Job re-scheduling (log overwrite)

**Symptom**: SLURM may re-schedule a job wholesale (node failure / load balancing). The sbatch script re-executes from the top on restart.

**Notes**: ① `log.run` written with `>` gets overwritten (the resume script switches to `>>` append); ② whether field data survives depends on the decompose handling — the `-force` variant wipes processors and restarts from 0 (data lost), the resume variant (conditional skip) continues from the newest processor time (data kept); ③ estimate rates with `sacct -j <jobid> -o Elapsed` (total runtime), not log-header timestamps.

## 5. Slow nodes (half-occupied CPUs)

**Symptom**: one case advances 1% in 20 h while same-family, same-length cases reach 50%+.

**Diagnosis**: the `ExecutionTime / ClockTime` ratio at the log tail — **below 90% means the node is being squeezed by neighbors** (healthy ≈ 99%).

**Action**: `scancel` → `sbatch --array=<id> --exclude=<slow-node> sbatch_resume_template.sh`. Resubmission does not guarantee a different node — **--exclude is mandatory**. Keep a record of offender nodes (e.g. g03r3n07, g11r3n16, g16r1n06, h07r2n13, f12r2n00, b01r4n16; 2026-12-30 added **b16r3n17, e09r3n09, b07r3n09** — see §13).

## 6. grep -P unavailable

**Symptom**: the cluster grep lacks Perl regex (`grep -P` errors out).

**Fix**: use `grep -E` (extended regex) or `sed -n 's/pattern/\1/p'` (capture groups) instead.

## 7. Pre-resubmission defense

**Iron rule**: before any resubmission (TIMEOUT resume / incomplete-timestep rerun / slow-node migration), **always inspect processor0 first**:

```bash
ls <case>/processor0/ | grep -E '^[0-9]' | sort -g | tail -1
```

- Intermediate times (> 0) present → **resume script** (skip decompose, `>>` log.run, keep progress);
- Only `0` → clean rerun script (-force, from scratch);
- **Unsure → stop and ask the user.**

**Broadened definition of destructive operations**: anything that overwrites or clears existing case data — explicit (`rm -rf`, `rsync --delete`) and **implicit** (`decomposePar -force`, `>` log overwrite, `tar` overwrite, `scp` overwrite) — is destructive; before running one, list what would be cleared and confirm.

**Resubmission defaults to resume**: the sbatch templates skip decomposePar conditionally (`scripts/sbatch_resume_template.sh`); for a deliberate clean rerun use the -force variant (`scripts/sbatch_template.sh`) and `tar`-back-up the processor directories first.

## 8. `set -u` before `module load` kills the job silently (2026-12-29)

**Symptom**: an sbatch script whose first lines are `set -u` then `module purge` exits with code 1 in 1–2 s; the `-o` file is created but empty (the module eval's unbound-variable error never reaches it).

**Fix**: load the environment first, **then** `set -euo pipefail` — exactly the order the production sbatch templates use: `module purge; module load …; source $FOAM_BASHRC; set -euo pipefail`. The compute-node `modulecmd` eval output references variables that are undefined at that point.

## 9. `bash script.sh` inside sbatch loses the `module` shell function (2026-12-29)

**Symptom**: `sbatch` wrapper does `bash _shared/harvest.sh`; the child bash reports `module: command not found` and everything downstream fails.

**Fix**: `source _shared/harvest.sh` in the same shell (the `module` function is a shell function injected by SLURM's login profile; a child bash does not inherit it unless `export -f`). Same reason: on the **login node**, a non-interactive `ssh <cluster> bash -s` has no `module` function either — test environment snippets with `ssh <cluster> bash -l -s`.

## 10. sbatch file created with `cat >` has no execute bit (2026-12-29)

**Symptom**: `sbatch` accepts the job, it FAILEDs in 0 s with an empty `-o` file; `scontrol show job` shows `Command=<path>` and `Reason=NonZeroExitCode`.

**Fix**: SLURM execs the batch script directly — `chmod +x` any script written by heredoc/`cat >` before `sbatch`, or submit with `sbatch --wrap`.

## 11. `nohup … &` is killed when the ssh session ends (2026-12-29)

**Symptom**: `ssh <cluster> bash -s <<EOF … nohup bash job.sh > log 2>&1 & … EOF` returns "started PID n", but 45 s later the log is empty and `pgrep` finds nothing.

**Fix**: the login node's session management kills the whole session cgroup on ssh exit (`KillUserProcesses`-style). Anything longer than the ssh call goes through `sbatch` (even 1 core); `nohup`, `setsid` and `disown` do not help. Also: redirect target of the nohup must exist **before** the line (`mkdir -p` first), otherwise the redirection fails before nohup even runs.

## 12. Compute-node bash is 4.2 (2026-12-29)

**Symptom**: `bad substitution` on `${var@Q}`, `${var,,}`, associative arrays declared with `declare -A` in some contexts, `mapfile -d`, etc.

**Fix**: write cluster-side bash as bash-4.2 compatible: no `${var@Q}`, lowercase via `tr`, `printf -v` instead of `mapfile`. Check with `bash --version` on the login node before relying on newer builtins.

## 13. "Slow node" can mean 75× slower with normal CPU efficiency (2026-12-30)

**Symptom**: three cases advanced 0.02–0.04 s of simulated time in 15 h while siblings on the same mesh advanced 0.5–0.7 s. `ExecutionTime/ClockTime` was **99.8–99.9 %** (the §5 diagnostic says "healthy"), solver iteration counts per step were identical to healthy cases (p_rgh 4+18, U 5–7, theta 1 each), yet the per-step wall time measured from consecutive `ExecutionTime` lines was **6–8 s vs 0.07–0.09 s** elsewhere. `scontrol show node` showed `CPUAlloc=32 CPULoad=22` (allocated but not loaded).

**Diagnosis that works**: measure per-step wall time directly — `tail -80 log.run | grep ^ExecutionTime | awk '{d=$3-prev; prev=$3} END{print d}'` — and compare against a healthy sibling. The ExecutionTime/ClockTime ratio is useless for MPI runs: busy-waiting ranks show 100 % CPU while waiting for a straggler. Iteration counts rule out a numerical cause.

**Action**: `scancel` → `sbatch --array=<ids> --exclude=<node>` — the same case on a different node went back to 0.09 s/step at once (70× recovery). Offenders this round: **b16r3n17** (two different cases slow there; a control case landed on it after the first exclude and was slow too), **e09r3n09**, **b07r3n09**. When one exclude lands you on another slow node, append it to the exclude list and resubmit; carry the full list.
