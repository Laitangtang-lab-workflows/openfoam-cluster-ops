# Harvest workflow (bringing finished cases back home)

> Three incidents codified into rules: **run stepwise — confirm the previous step succeeded before starting the next**.

## Overall flow (five steps, strict order)

```
① Detect completion (End marker)
② Reconstruct segment-end times on the cluster (reconstructPar -time "list")
③ Pack + rsync back to local
④ Unpack and verify locally (expected time dirs present)
⑤ Whitelist-delete on the cluster (only cases that passed ④)
```

## ① Detect completion

```bash
ssh <cluster> 'cd ~/cases && for c in $(cat cases.txt); do
  grep -q "^End$" "$c/log.run" && echo "$c"
done'
```

**Caution**: 100% progress ≠ finished (rounded display); the `End` marker is mandatory.

## ② Reconstruct segment-end times on the cluster

For a running case, the time dirs live inside the processor* dirs (decomposed). Before harvesting, reconstruct them to the case root:

```bash
ssh <cluster> 'source $HOME/OpenFOAM/OpenFOAM-9/etc/bashrc
module load compiler/gcc/9.3.0 mpi/openmpi/openmpi-4.1.5-gcc9.3.0
source $HOME/OpenFOAM/OpenFOAM-9/etc/bashrc
cd ~/cases/<case>
reconstructPar -time "0.80,1.12,1.46,1.80,2.14"    # segment-end time list
'
```

**Key**: the OF environment must be sourced, otherwise `command not found`.

## ③ Pack + transfer back

```bash
# Pack on the cluster (to the home directory, not /tmp)
# 🚨 constant/ MUST ride along (iron rule ④), otherwise local can only substitute a
# different mesh — planting a hidden mismatch
ssh <cluster> 'tar czf ~/harvest_<case>.tar.gz -C ~/cases/<case> 0/ 0.80 1.12 ... constant/ system/ log.run'

# rsync back (resumable)
rsync -az <cluster>:harvest_<case>.tar.gz ~/results/
```

## ④ Verify locally

```bash
mkdir -p ~/results/<case>
tar xzf ~/results/harvest_<case>.tar.gz -C ~/results/<case>
# verify: expected time dirs present (e.g. ≥5 segment ends + 0/)
ls ~/results/<case>/ | grep -cE "^[0-9]"
# verify the mesh trio too (a batch is not "harvested" until this passes on at least one case):
ls ~/results/<case>/constant/polyMesh/points ~/results/<case>/constant/triSurface/ ~/results/<case>/processor0/constant/polyMesh/points
reconstructPar -time <latest>   # must succeed on the spot-checked case — fields alone prove nothing
```

## ⑤ Whitelist delete

```bash
# fixed whitelist only (NEVER dynamic grep-End detection!)
for c in caseA caseB caseC; do
  ssh <cluster> "rm -rf ~/cases/$c"
done
```

## Five iron rules (incident-certified)

| Rule | Incident origin | Note |
|---|---|---|
| **Delete only against a fixed whitelist** | a dynamic `grep End` deleted cases that finished inside the harvest window | conditions change inside the operation window |
| **A failed step must block** | after `reconstructPar command not found`, `\|\| tail` swallowed the error and rm proceeded | use `exit 1`, not `\|\| tail` |
| **Transfer and delete are separate steps** | one failing step in a merged script cascaded | confirm each step before the next |
| **constant/ must ride along in the pack** | harvest of a 27-case batch (2026-10-27, details below) | a pack missing constant/ forces a local mesh substitute that mismatches the cluster-side mesh |
| **The mesh trio rides along on every path, and "harvested" means renderable** | rolling incremental harvest of 36 cases (2026-11 → 12-22, Incident 3) | a rule attached to one step is skipped when the step is skipped — the first incremental pulls `constant/` + `processor*/constant/` + `system/` once; local verification runs a real `reconstructPar` on a spot-checked case |

## Incident 1: pack missing constant/ → ParaView refuses the whole batch (2026-10-27, 27 cases)

**What happened**: the 27 harvest packs contained only `0/ time-dirs system/ log.run`. The cluster-side sbatch meshes were **generated on the spot by snappyHexMesh** (the bundle carries only STL sources, no polyMesh); after harvest, a local constant/polyMesh was substituted with matching cell/face totals, but the face split between the `nozzle_outnozzle`/`nozzle_tipnozzle` patches differed by 8 faces (312/336 locally vs 316/332 on the cluster) — snappy's face assignment at the STL out/tip junction carries machine-to-machine floating-point differences. The ParaView OpenFOAM reader validates mesh face counts per patch against the field patch segment counts and, on mismatch, reports `Number of cells/points in mesh and field don't match` and refuses all fields — all 27 cases failed to open. By then the cluster side had already been deleted per procedure; the true meshes were gone forever.

**The repair posture** (field data is the only trusted anchor): the `phi` (surfaceScalarField) patch-segment nonuniform counts in a time dir equal the true face counts of each patch at write time — correct the local boundary file's `nFaces` from them and shift `startFace` accordingly (subsequent patches +4/+8, keeping first-to-last contiguous and summing to the faces total). Verify with a startFace-chain check + a pvpython spot check, zero errors. In the boundary file the nFaces line comes **before** the startFace line — mind an awk state machine not clearing the previous rule's flag early (this was botched twice in one session and rolled back from boundary.bak).

**Prevention**: harvest packs always include constant/; if a mesh can only be substituted after the fact, immediately spot-check whether any time dir's phi patch counts match the boundary nFaces.

## Incident 2: local mesh substitution skipped surfaceFeatures → feature edges mis-snapped in the 0-system (closed 2026-10-28)

**What happened**: after the missing-constant/ incident, the local re-mesh command chain ran only `blockMesh + snappyHexMesh` and **skipped `surfaceFeatures`**. The eMesh carried by the deployment bundle from TEMPLATE (`triSurface/nozzle.eMesh` and `extendedFeatureEdgeMesh/`, both places) is a snapshot in the generator's coordinate system (the 0 system), while the STL had been translated by 0.23 — snappy snapped along feature edges systematically offset by 0.23 mm, producing systematically degraded meshes (max non-orthogonality 61.2° vs the correct 52.8°; nozzle patch faces 312/336 vs 316/332, mismatching the fields). The eMesh files "happening to exist" made skipping surfaceFeatures look harmless — **the trap hides in "file present, wrong coordinate system"**.

**Diagnostic fingerprints**: degraded = non-orthogonality ≈61.15° / skewness ≈1.52 / patch **312:336**; correct = ≈52.84° / ≈3.38 / **316:332** (= field phi patch counts). Five control runs (WSL serial/parallel, older STL, older eMesh, cluster environment) all landed on 52.84° — the environment was innocent; the final reproduction matched the degraded version on every metric. snappy is highly deterministic across machines at the same version — when quality looks off, suspect the inputs (especially the feature-edge coordinate system), not the machine.

**Iron rule**: local re-meshing always runs the full generator chain (including surfaceFeatures), never a hand-shortened one; deployment bundles must not carry eMesh (generate on the spot, mandatory); before archiving a mesh, check that the boundary nozzle face counts equal the field phi patch counts.

## Incident 3: rolling incremental harvest never pulled the mesh trio → 36 harvested cases unreadable, and a local accident then made the loss permanent (2026-11 → 2026-12-22)

**What happened**: the 36-case batch (27 main + 9 Wi=10) was harvested with the incremental path only — rsync of `processor*/<time>` dirs plus `reconstructPar -newTimes` segment ends, six waves under quota pressure. Nobody ran the tar pack of step ③, so iron rule ④ ("constant/ must ride along") was never exercised: the local library received 200–270 field files per case but no `constant/polyMesh`, no `processor*/constant/` (decomposed mesh), no `triSurface`. ParaView cannot open any of it; `reconstructPar` cannot run either (it needs the processor meshes). The gap went unnoticed for weeks because the local verification only counted time dirs. Then on 2026-12-22 an AI cleanup command deleted the whole library by mistake (quoting loss in an inline `wsl -e bash -c '…'`), and with `discard` mounted the freed blocks were unmapped within minutes — only ~40% of the field files were carved back from the raw vhdx.

**Why the earlier rule did not catch it**: Incident 1 fixed the *pack* path ("include constant/ in the tar"), and the five-step pipeline is written around that pack. The incremental path was documented as "insurance", but under quota pressure it became the *only* path — the rule lived on a step that was silently skipped.

**Repair posture (what did and did not work)**: the meshes could be rebuilt bit-for-bit because the frozen dictionaries, the deployed STL and the cluster snappy environment were all still available (verified against a gold case and against `reconstructPar` md5 of surviving segment ends); the directory tree with names was rebuilt from the jbd2 journal. Field data could not be: UNMAP had released most blocks. If the mesh trio had been on disk, the fields would have been usable the same day.

**Prevention (added to the workflow above)**: ① the first incremental rsync of every case pulls the mesh trio once (small, one-off); ② local verification checks the trio and runs a real `reconstructPar` on a spot-checked case, not just a time-dir count; ③ treat "harvested" as a claim about *renderability*, never about file counts; ④ keep one off-WSL tar of any batch you cannot afford to rerun — on a `discard`-mounted WSL disk a deletion is permanent within minutes.

## Harvest cadence: harvest at End, roll continuously (storage-first, decided 2026-11-11)

While a large batch runs, **harvesting does not wait for batch completion**: the periodic patrol (or `patrol.sh`) finds a case at End → immediately run the five-step pipeline → delete on the cluster once local verification passes, rolling quota free for the next deployment. One nine-case line was harvested in six waves this way — a single case's full-history tar runs 1.2–1.4G, and letting it pile up to batch end would have held 10G+ of quota extra.

Two companions:

- **Incremental insurance for long cases**: for cases expected to run days, the patrol also does `reconstructPar -newTimes` + an rsync incremental of the new times (progress survives NODE_FAIL and slow-node churn); nothing is deleted on the cluster until End, then the full harvest runs. **The first incremental of every case must also pull the mesh trio once** — `constant/` (polyMesh + triSurface + extendedFeatureEdgeMesh), `processor*/constant/` and `system/` (tens of MB per case) — otherwise the rolling harvest ends with fields that nothing can render (Incident 3).
- **Quota pressure from running cases** is handled by `prune_keepseg.sh` (segment ends + sliding window) capping per-case footprint. Division of labor: prune manages processor build-up of running cases; fast harvest releases finished cases wholesale.

## Automatic harvest loop

See `scripts/auto_cycle.sh` — runs steps ①–⑤ automatically (with safety verification), one round every 10 minutes, logging automatically.
# Appended 2026-12-29 (work5 sep27 harvest, OpenFOAM-9 cluster build)

## `reconstructPar -time` does not accept a list on this build

**Symptom**: `reconstructPar -time "(0.78 0.80 0.82 …)"` → `rejected ill-formed or empty range: (` / `No times selected`, and the same for a comma-separated list.

**Fix**: this OpenFOAM-9 build only parses a **single time** (`-time 0.78`) or a **range** (`-time 0.86:1.18`). For segment-end ±N snapshots call it once per segment with `-time "s-0.04:s+0.04"` (five 0.02-spaced dirs). Build the range strings offline (bash 4.2 has no float arithmetic) and hard-code them into the harvest script as a `CASES=( "case|a:b c:d …" )` array — do not `read` them from a file inside sbatch (a `read` loop that works on the login node came back empty on the compute node).

## Snapshot integrity check must cover every field, and count missing files as broken

**Symptom**: after a disk-full incident, a prune-time integrity check that only tailed `tau.paste` (and skipped processors where the file was absent) passed two snapshots that were actually truncated (one missing `p_rgh`, one with a truncated `phi`); the resume then died in 12 s with `cannot find file …/p_rgh` and `keyword internalField is undefined in …/phi`.

**Fix**: for every `processor*/<time>/*` file check that the last 200 bytes contain the OpenFOAM end marker `// ***`, and treat a file count below the expected set as **broken**, not as "nothing to check". Check the newest **two** snapshots; delete a broken newest one and resume from the next complete one. The solver in this project writes `tauMF`/`theta.paste`, not `tau.paste` — never hard-code one field name.

## Disk-full is the default outcome of `writeInterval 0.02` × 27 cases on a 100 G quota

**Numbers**: 27 cases × 16 processors × ~110 snapshots ≈ 270 G if run to endTime; the quota was hit at **7 h** (97 G). Prune on day one, not "at first patrol tomorrow".

**Prune set that keeps resume + judgment intact**: `{0} ∪ {newest 2 snapshots} ∪ {each already-written segment-end sample ±0.04 s}` → 173 of 958 snapshots kept, ~47 G freed. The prune script must run through stdin (`ssh … python3 - --apply < script`) because when the disk is full even `scp` of a 3 KB script fails with `No space left on device`; the login node has only python2, so wrap with `module load python/3.8.10`.
