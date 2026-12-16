# srbminer

Dockerized [SRBMiner-Multi](https://github.com/doktor83/SRBMiner-Multi) that
**actually runs under Vast / HiveOS / plain `docker run`** — most SRBMiner
images silently do nothing under a container runtime because upstream
SRBMiner refuses to run when it detects Docker. This one works around that.

Image: [`swamp7/srbminer`](https://hub.docker.com/r/swamp7/srbminer)

## Tags

| Tag | SRBMiner-Multi version | Notes |
|---|---|---|
| `swamp7/srbminer:latest` | 3.9.7 | rolls forward with each release |
| `swamp7/srbminer:3.9.7` | 3.9.7 | **NEW: `emberpow` (Nember) algo — 0.85% fee**, pool `eu.rplant.xyz:7000`; `neb` NVIDIA bump; **NEW: `--gpu-kernel` per-GPU-per-algo kernel selection**; **NEW: low-power `noid` kernels for RTX 3000/4000/5000** (currently `noid` is the only algo with alt kernels); AMD Vega progpow fix |
| `swamp7/srbminer:3.9.6` | 3.9.6 | `neb` bumps on NVIDIA + AMD; `quantus` NVIDIA bumps; **`noid` NVIDIA efficiency improved "a lot"**; **⚠️ BREAKING: removed `oggpow` algorithm** |
| `swamp7/srbminer:3.9.5` | 3.9.5 | `neb` bumps on NVIDIA + AMD; `noid` AMD bump; **NEW CPU algos: `randomx2` (Zycord) + `randomzecnero` (Zecnero)** — both 0.85% fee |
| `swamp7/srbminer:3.9.7` | 3.9.4 | **NEB hardfork prep — activates block 30420, one attempt runs on both models post-fork (split mining breaks); miner does NOT auto-switch, manual update required after fork**; `neb_tess`/`neb_kepler` removed post-fork; AMD `quantus` bumps; `panthera` devfee → **0%**; **⚠️ BREAKING: removed `verushash` algorithm** |
| `swamp7/srbminer:3.9.3` | 3.9.3 | NEW: `neb` for AMD GPUs; `pearlhash` efficiency on RTX 2000/3000/4000/5000; fine-tuner can now go lower on core voltage — **re-run `--gpu-power-tuner-reset` to pick up new VDDC targets** (manual `--gpu-vddc-offset` users should re-check their value) |
| `swamp7/srbminer:3.9.2` | 3.9.2 | `neb` improvements; new `neb_tess`/`neb_kepler` aliases for mining only one model; NEB hashrate now reports standard 30s average; `randomjuno` fix; **default OC delay is now 0 seconds** (use `--oc-delay` to restore a pause) |
| `swamp7/srbminer:3.9.1` | 3.9.1 | **NEW: `neb` (Neural Engine Byte) algorithm for NVIDIA — 1.5% dev fee**; hashrate/power fluctuates per block between Kepler and TESS (normal); pools: Suprnova, K1; new `--hashrate-report-interval` flag |
| `swamp7/srbminer:3.9.7` | 3.9.0 | `quantus` NVIDIA bumps; many NVIDIA `pearlhash` fine-tunings |
| `swamp7/srbminer:3.8.9` | 3.8.9 | minor `pearlhash` efficiency on RTX 3000/4000/5000; **NEW: RTX 2000 + CMP 40HX/50HX can lock mem 405/810 MHz on pearlhash**; **NEW: AMD RDNA OC support on Linux**; new `--gpu-vddc-offset` flag; Windows AMD RDNA4 driver 25.x+ pearlhash start fix |
| `swamp7/srbminer:3.8.8` | 3.8.8 | `pearlhash` efficiency on RTX 3000/4000/5000; AMD RDNA3/RDNA4 `pearlhash` bumps; efficiency fine-tuner fixes; `fishhash` devfee now **0%**; **⚠️ BREAKING: removed `--gpu-extra-config` flag** |
| `swamp7/srbminer:3.8.7` | 3.8.7 | minor `pearlhash` efficiency on RTX 3000/4000/5000; fine-tuner fixes; new `--gpu-power-tuner-value` flag; default allowed hashrate loss for fine-tuner is now 3% |
| `swamp7/srbminer:3.8.6` | 3.8.6 | `pearlhash` efficiency on RTX 3000/4000/5000; `quantus` bumps on RTX 2000/5000 + AMD |
| `swamp7/srbminer:3.8.5` | 3.8.5 | fine-tuner fixes; new `--gpu-power-tuner-reset` to delete the saved profile for the current OC |
| `swamp7/srbminer:3.9.7` | 3.8.3 | `quantus` bumps on RTX 3000/4000/5000; **`pearlhash` hashrate/power fluctuation fix**; efficiency fine-tuner polish |
| `swamp7/srbminer:3.8.2` | 3.8.2 | efficiency fine-tuner improvements; minor `pearlhash` bump on RTX 5000; bug fixes |
| `swamp7/srbminer:3.8.1` | 3.8.1 | **NEW `--gpu-power-tuner` feature** — Linux + NVIDIA + root required; auto-tunes OC for lower power consumption (needs core-clock lock, skips stock-clock GPUs; miner may restart during tuning); `quantus` NVIDIA bumps; `noid` AMD bumps; `pearlhash` bumps on A100/CMP170HX + RTX 2000/3000/4000/5000; new `--gpu-power-tuner-loss` flag |
| `swamp7/srbminer:3.8.0` | 3.8.0 | `pearlhash` bumps on RTX 3000/4000; minor RTX 5000 `pearlhash`; AMD ELLESMERE `quantus` improvements |
| `swamp7/srbminer:3.9.7` | 3.7.6 | `pearlhash` bumps on RTX 3000/4000; `quantus` bumps on NVIDIA + AMD; minor `noid` bumps on RTX 3000/4000/5000 |
| `swamp7/srbminer:3.9.7` | 3.7.5 | `noid` bumps on NVIDIA + AMD; `quantus` bumps on NVIDIA; **NEW: `noid` support for SM80 (A100, CMP 170HX)**; minor `pearlhash` bump on RTX 5000 |
| `swamp7/srbminer:3.7.4` | 3.7.4 | `pearlhash` bumps on NVIDIA RTX 2000 + RTX 5000; `quantus` bumps on some AMD GPUs; bug fixes |
| `swamp7/srbminer:3.9.7` | 3.7.3 | **3.7.2's experimental `--pearl-k1` kernel is now DEFAULT** on Ampere SM86 / Ada SM89 / Blackwell SM120 — **OC MUST be re-tuned** (mem clock 810 MHz, start with `--gpu-plimit` + `--gpu-coffset`; errors `E2001`/`E1027` = coffset too high); AMD `pearlhash` bumps, NVIDIA `quantus` bumps; **removed flags**: `--pearl-k1`, `--pearl-k2`, `--tls-cert-sha256`; **removed**: QUIC protocol for `quantus` (stratum pools only now, e.g. `quantus.suprnova.cc:7072`) |
| `swamp7/srbminer:3.9.7` | 3.7.2 | experimental `--pearl-k1` kernel for RTX 3000/4000/5000 (Ampere SM86, Ada SM89, Blackwell SM120); `quantus` bumps on NVIDIA + AMD; removed flags: `--bc250`, `--gpu-progpow-safe`, `--noid-no-pause` (noid-no-pause is now the default). **Superseded by 3.7.3 which makes `--pearl-k1` the default.** |
| `swamp7/srbminer:3.7.1` | 3.7.1 | `quantus` improvements on AMD and Intel GPUs |
| `swamp7/srbminer:3.9.7` | 3.7.0 | Intel ARC GPU support on `quantus`; minor `pearlhash` bumps on NVIDIA; hashrate stats now 1m/15m/1h/6h; integrated GPUs auto-excluded (opt back in with `--enable-igpu`) |
| `swamp7/srbminer:3.9.7` | 3.6.9 | **huge `pearlhash` efficiency gains on NVIDIA** — same or better hashrate at much lower power across all archs except SM70 (V100) and SM103 (B300); power-limited cards (H200/B200) get a hashrate boost; `quantus` bumps on AMD + RTX 5000 |
| `swamp7/srbminer:3.9.7` | 3.6.8 | `pearlhash` hashrate bump on NVIDIA (mostly RTX 3000); added `quantus` support for AMD ELLESMERE (RX 4xx/5xx); focus on max hashrate over efficiency (upstream warns of coming Pearl FP8 fork — see [pearl-research-labs/pearl#311](https://github.com/pearl-research-labs/pearl/pull/311)) |
| `swamp7/srbminer:3.9.7` | 3.6.7 | `quantus` perf bumps on RTX 2000/3000/4000/5000; `noid` perf bumps on RTX 3000/4000/5000; **devfee lowered to 2%** on `noid` + `quantus`; autotune now reruns on version change; bug fixes |
| `swamp7/srbminer:3.6.6` | 3.6.6 | `quantus` perf bumps on NVIDIA SM70/SM90/SM100/SM103/SM120 (V100, H100/H200, B200, B300, RTX 5000) and on AMD |
| `swamp7/srbminer:3.9.7` | 3.6.5 | `quantus` perf bumps on all supported NVIDIA GPUs; removed `neuromorph` algorithm |
| `swamp7/srbminer:3.6.4` | 3.6.4 | NEW algorithm `quantus` (Quantus Network) for NVIDIA + AMD RDNA (2.5% fee); QUIC/stratum pool support via new `--tls-cert-sha256`; pools: `eu.lproute.com:5660` / `quantus.suprnova.cc:7072`; use driver 580+ on RTX 5000 |
| `swamp7/srbminer:3.9.7` | 3.6.3 | NEW algorithm `noid` (Parano1d) for RTX 3000/4000/5000 + H100/B200/B300 and AMD RDNA 2/3/4 (3% fee, driver 580+ on NVIDIA, pool: `noid.suprnova.cc:3337`); randomx family minor perf; new `--noid-no-pause` flag |
| `swamp7/srbminer:3.6.2` | 3.6.2 | pearlhash bumps on H100/H200/B200/RTX 4000; minor CMP 70HX/90HX/170HX/A100 bumps; progpow fix on newer ROCM; new `--cpu-threads-percent` flag |
| `swamp7/srbminer:3.6.1` | 3.6.1 | **NEW B300 pearlhash support** (~706 TH/s @ 920W with `--gpu-cclock 1600`); B200 + unlocked CMP 70HX bumps; minor RTX 5000 bump |
| `swamp7/srbminer:3.6.0` | 3.6.0 | AMD RDNA pearlhash, RTX 2000/CMP 40HX/50HX pearlhash speed+efficiency, optional `--pearl-k2` kernel for 2080Ti/50HX. First build with container-detection fix. |
| `swamp7/srbminer:3.4.1` | 3.4.1 | previous build — has the container-detection problem, prefer `:3.6.0+` |

## Usage

```bash
docker run --gpus all swamp7/srbminer:3.9.7 \
    --algorithm pearlhash \
    --pool prl-us.kryptex.network:7048 \
    --wallet YOUR_KRYPTEX_ID \
    --worker rig01
```

`docker logs <container>` streams the miner's full output (hashrate, shares,
errors) — no volume mount required.

To capture the log to a file on the host as well, mount a directory and pass
`--log-file`:

```bash
docker run --gpus all -v /var/log/srb:/log swamp7/srbminer:3.6.0 \
    --algorithm pearlhash --pool ... --wallet ... --worker ... \
    --log-file /log/srb.log
```

The entrypoint detects a user-supplied `--log-file` and skips its internal
plumbing in that case.

## Why the extra entrypoint

SRBMiner has two anti-analysis checks that make it silently exit (code 0)
in a container after printing only `Detecting GPU devices...`:

1. It probes `/.dockerenv` and refuses to run if it exists.
2. It reads its parent process's `/proc/PPID/stat` and appears to bail if
   the parent looks like a container init (runc-init as PID 1).

The entrypoint removes `/.dockerenv` and keeps `bash` as SRBMiner's parent
process (no `exec` replacement). It also pipes SRBMiner's `--log-file` output
through a FIFO to bash's stdout so `docker logs` isn't blank — SRBMiner's
console output is `isatty()`-gated and would otherwise be invisible in a
non-TTY container. A PTY wrapper (`unbuffer`, `script`) re-triggers the
container-detection abort, so the FIFO is what actually works.

Everything else in the image is just glue: OpenCL ICD registration for
NVIDIA (nvidia-container-runtime doesn't install it), `libjansson4`, and
`ln -sf libnvidia-ml.so.1 libnvidia-ml.so` so NVML resolves.
