# localllm + qwen Commands Design

**Date:** 2026-09-11 (amended same day: client/server split, qwen on Linux, caffeinate)
**Status:** Approved

## Overview

klaus (M4 Max MacBook, 36 GB) ran a hand-built local LLM stack: llama.cpp
compiled from source with Metal, a 21 GB Qwen GGUF parked in `~/Downloads`,
`llama-server` launched by hand in tmux with a long tuned flag set, the
qwen-code CLI installed ad-hoc via `npm -g`, and hand-written
`~/.qwen/settings.json` + `~/.qwen/.env`. Reproducing that on the next
personal Mac meant re-reading shell history. An amun plugin was evaluated
and rejected — the stack needs no root, no OS state and no daemon, macOS is
amun's weakest platform, and the §14.1 verification gate cannot exercise
Metal or a 22 GB model. This is gear + seshat territory: gear ships the
binaries and the operator command; the dotfiles bundle `llm.qwen.local`
owns the configuration.

Two commands:

- **`localllm`** — wrapper over brew's prebuilt Metal `llama-server`:
  `serve` / `pull` / `status` / `stop` / `config`. Models are pulled at
  runtime (resumable, sha256-verified) into
  `~/.local/share/localllm/models/`.
- **`qwen`** — the qwen-code CLI, npm global pinned to an exact version
  under brew node.

## Requirements

- One-command install on a fresh Mac (gear lazy dispatch), one command to
  serve, config declared per-device via seshat variables.
- No LaunchAgent, no resident 22 GB model: serve is foreground/on-demand
  (`tmux new -s llm 'localllm serve'`), matching real usage.
- Model download never happens in gear setup (gear's `run` swallows setup
  output — a 22 GB download would look like a hang) and must resume after
  interruption.
- Setup stays sudo-free; everything lands in `$HOME` (+ brew prefix via
  brew itself).

## Architecture

```
com/localllm/
├── setup-darwin      # exec install.sh
├── install.sh        # guard + brew llama.cpp + copy payload to ~/bin
├── remove-darwin     # rm ~/bin/localllm ONLY (see Key decisions)
└── localllm          # the payload (VERSION= answers --version)
com/qwen/
├── setup-darwin      # exec install.sh (brew node)
├── setup-linux       # exec install.sh (any node: system, mise, asdf)
├── install.sh        # npm install -g @qwen-code/qwen-code@<pin>
├── remove-darwin     # npm uninstall -g
└── remove-linux      # npm uninstall -g (same prefix logic)
```

Configuration precedence in the payload: built-in defaults (the
klaus-proven stack: Qwen3.8-27B-UD-Q6_K, 127.0.0.1:8080, ctx 65536, KV
q8_0) < `~/.config/localllm/config` (seshat-rendered KEY=VALUE, bundle
`localllm.server` in the dotfiles repo) < environment (`KV_QUANT=f16
localllm serve`). `LOCALLLM_CONFIG`, `LOCALLLM_DATA_DIR` and
`LLAMA_SERVER` relocate config/models/binary — tests use them so they
never touch real state.

Client/server topology (dotfiles side): the seshat bundles are split so a
machine can be either or both. `localllm.server` owns
`~/.config/localllm/config` (model, flags, `bind` — `127.0.0.1` serves
that machine only, `0.0.0.0` serves the LAN/tailnet) and requires
`localllm`; `llm.qwen.local` owns `~/.qwen/*` (client) with a
`server_host` variable (default `127.0.0.1`; point it at the serving
machine's IP/name for the remote topology) and requires only `qwen`, on
darwin AND linux. klaus installs both; a client-only box (e.g. the Omarchy
T14) installs just `llm.qwen.local`.

## Key decisions

- **brew's prebuilt llama.cpp over the historical source build.** Metal is
  enabled in the bottle; a cmake toolchain and a `~/dev/llama` checkout on
  every Mac bought nothing. `LLAMA_SERVER=` remains as an override for a
  custom build.
- **On-demand foreground serve, no LaunchAgent.** gear ships operator
  commands, not services (the ts precedent); a resident 22 GB model on a
  36 GB laptop is a real cost. `exec` after writing the pidfile makes the
  pidfile the server's own pid.
- **Runtime model download to a stable `.partial` path.** `curl -fL -C -`
  resume requires a stable partial path; gear's mktemp-staging house rule
  applies to install staging, not runtime artifacts. sha256 pinned from
  HuggingFace LFS metadata when set.
- **`stop` is identity-checked, never pkill.** The pid must both be alive
  and have comm `llama-server`; a recycled pid or a manually-run server is
  never killed. No `kill -9` — a stuck server is surfaced, not shot.
- **Conservative `remove-darwin`.** `gear update` = remove + setup;
  removing brew llama.cpp, models, or the seshat-owned config there would
  churn brew and orphan seshat state on every update. Wrapper only.
- **No foreign-binary guard for `qwen`.** npm's global bin
  (`/opt/homebrew/bin/qwen`) is exactly where our install lands — a
  kora-style guard would refuse forever on every machine that ever
  installed it. `localllm` keeps the guard (the moreutils-`ts` lesson).
- **Linux qwen installs sudo-free into `~/.local` when needed.** System
  npm prefixes like `/usr` (Omarchy ships system node) are root-owned;
  when the prefix isn't user-writable, `npm_config_prefix=$HOME/.local`
  puts the global under `~/.local/bin` (on PATH via the dotfiles). mise
  and asdf get a post-install reshim so the new bin resolves for gear's
  `command -v` gate. No node install on Linux — npm is required, with a
  pointer to `amun development` (the setup script's only hard dep).
- **`serve` holds a darwin idle-sleep assertion** (`caffeinate -i -w $$ &`
  before the exec): remote clients need the serving Mac awake, and `-w`
  ties the assertion to llama-server's own lifetime without disturbing the
  pidfile semantics. Lid-close still sleeps — a remote-serving Mac should
  be on power with the lid open (or use `caffeinate` display assertions
  out of band).
- **Speculative decoding is a first-class config key (`SPEC_TYPE`), not
  `EXTRA_ARGS`.** An unquoted two-word value in the sourced config file
  (`EXTRA_ARGS=--spec-type draft-mtp`) parses as an env-assignment plus a
  command — a landmine. `SPEC_TYPE=draft-mtp` is one token; the wrapper
  expands it to `--spec-type <value>` when set and non-`none`. Off by
  default: measured on klaus (M4 Max, Qwen3.8-27B UD-Q6_K, build 10809),
  draft-mtp is +33% on code at temp 0 (15.2 vs 11.4 tok/s), +15% at the
  qwen client's real sampling (13.7 vs 11.9, 78.8% acceptance), but
  **−13% on prose** (11.5 vs 13.2) — and upstream reports net LOSS on
  Metal for small/MoE models (ggml-org/llama.cpp#23752), so enable per
  machine/model only after an A/B benchmark. Requires MTP tensors in the
  GGUF (the unsloth Qwen3.8-27B file has them).
- **Exact npm pin** (`@qwen-code/qwen-code@0.23.3`) so `gear info`
  INSTALLED vs AVAILABLE comparison stays meaningful.

## Known limitations

- gear's `run` expands `$@` unquoted (run:51): subcommand args must stay
  space-free. All current subcommands are single words.
- Version pins (`LOCALLLM_VERSION`, `QWEN_VERSION`, the model sha256 in
  the payload defaults and the bundle) drift by hand, like every gear pin.
- `localllm` alone runs on built-in defaults; per-device model choice
  lives in the seshat bundle (`seshat install llm.qwen.local --set
  model_file=…`). If qwen-code's runtime rewrites a bundle-OWNED key in
  `~/.qwen/settings.json` (it normally only touches unmanaged keys like
  `/ui`), seshat blocks with exit 2 by design — remedy: re-run
  `seshat install llm.qwen.local`.
- `pull` against an already-complete `.partial` fails (HTTP 416): delete
  the `.partial` and re-pull.
- darwin-only. `setup-debian` (prebuilt Linux llama.cpp is CPU/Vulkan;
  CUDA needs a build) and the bundle's `platforms:` lift are the follow-up
  for aeolus-class machines.

## Amendment 2026-10-11 — Linux runtime and router mode (1.3.0)

- **Debian/Linux install.** `setup-debian`/`setup-linux` (+ `remove-*`) are
  one-line stubs into `install.sh`, which on x86_64 Linux downloads upstream's
  prebuilt archive (`llama-<build>-bin-ubuntu-vulkan-x64.tar.gz`, or the CPU
  archive with `LOCALLLM_LLAMA_FLAVOR=cpu`) from the nightly build tag behind
  the GitHub "latest" release (`v0.6.0` → `nightly-tag.txt` → `b11429`),
  verifies the GitHub-published sha256, unpacks it under
  `~/.local/opt/llama.cpp/<build>-<flavor>/` (flat layout; libraries beside
  the binaries) and writes exec wrappers `~/bin/llama-server`,
  `~/bin/llama-bench` through a `current` symlink. Pins live next to
  `LOCALLLM_VERSION` as `LLAMACPP_BUILD` + two digests (names avoid "VERSION"
  so `gear info` keeps reporting the command version). Root-level deps
  (libvulkan1, mesa-vulkan-drivers) are only reported — gear never sudoes.
- **Router mode** (opt-in via `MODEL2_ALIAS`): one `llama-server
  --models-preset ~/.local/state/localllm/models.ini --models-max N` exposes
  two model ids. The preset is regenerated on every `serve` from the config:
  shared flags in `[*]` (so an alias may override them), per-alias tokens from
  `MODEL_ARGS`/`MODEL2_ARGS` (`key=value`, long flag names, no spaces — JSON
  such as `chat-template-kwargs={"enable_thinking":false}` qualifies).
  `MODEL2_FILE` empty = the same GGUF under two aliases (Qwen3.8-27B as
  `-code` with thinking off and `-think` with `reasoning-effort`); set it for a
  second GGUF (`pull` fetches both). Nothing model-specific goes on the CLI:
  the router copies its CLI args onto every child. New keys also:
  `SERVER_ENV` (exported before exec, e.g. `GGML_VK_PREFER_HOST_MEMORY=1` for
  APUs) and `SLEEP_IDLE` (`--sleep-idle-seconds`, both modes). Single mode
  (klaus/minerva) is byte-for-byte the 1.2.0 invocation.
- **Service.** The dotfiles bundle ships a Linux-only `systemd --user` unit
  (`~/.config/systemd/user/localllm.service`); enabling it plus
  `loginctl enable-linger` is operator state. gear still ships only the command.
- **Pull** verifies with `sha256sum` (Linux) or `shasum` (macOS) and lets the
  checksum decide when `curl -C -` gets HTTP 416 on an already-complete
  `.partial`.
- First Linux host: travelblock.lan (Ryzen 7 7840U / Radeon 780M, RADV
  Vulkan). Known limitations above: "darwin-only" is lifted; prebuilt remains
  x86_64 Linux CPU/Vulkan (CUDA/ROCm need a build + `LLAMA_SERVER=`).
- **MTP on Vulkan (travelblock, 2026-10-11):** `spec-type=draft-mtp` per alias
  gave +65 % on code (5.4 → 9.0 tok/s, 80 % acceptance) and +33 % on prose
  (7.2 tok/s) for the dense Qwen3.8-27B UD-Q3_K_XL on the Radeon 780M — the
  prose loss seen on Metal does not generalise; keep A/B-ing per machine.

## Amendment 2026-11-11 — Unsloth Dynamic 3.1 default (1.3.1)

- Unsloth re-uploaded the Qwen3.8-27B GGUFs from 2-bit to 6-bit as "Dynamic
  3.1" (repo commits "New UD3.1 quants", 2026-11-10/11) under the **same file
  names**; only the sha256 changed (`UD-Q6_K`: `c9c20681…` → `6cac55f8…`;
  `UD-Q3_K_XL` was not re-cut and keeps `8c2a45ff…`). The wrapper default and
  the `localllm.server` bundle default now carry the UD3.1 digest.
- `pull` treats a present file as done, so a box upgrades by moving the old
  GGUF aside (`mv Qwen3.8-27B-UD-Q6_K.gguf Qwen3.8-27B-UD-Q6_K.ud30.gguf`),
  setting the new digest (`seshat install localllm.server --set
  model_sha256=…`), `localllm pull`, then `localllm stop` + `serve`. The
  running server keeps its mmap of the renamed inode, so the download can
  happen while the old file still serves. klaus upgraded this way 2026-11-11.

## Amendment 2026-11-21 — upstream prebuilt llama.cpp on macOS too (1.4.0)

- Inkling 2 Mini (Thinking Machines, released 2026-11-20) needs the looped
  `inkling2_loop` architecture that mainline llama.cpp merged the same day
  (ggml-org/llama.cpp#32694, first in nightly b12598+). Homebrew's bottle was
  1.0.0 = b12359 and klaus still ran 0.9.0 = b12110, so "brew's prebuilt
  Metal llama-server" (the 2026-09-11 decision) became the bottleneck.
- `install.sh` now installs upstream's prebuilt **macOS arm64** archive
  (`llama-<build>-bin-macos-arm64.tar.gz`, flat layout like the Linux one,
  ad-hoc linker-signed, Metal + Accelerate backends) under
  `~/.local/opt/llama.cpp/<build>-metal` with the same `current` symlink and
  `~/bin/llama-server` / `llama-bench` exec wrappers the Linux path uses.
  Pins are per platform: `LLAMACPP_BUILD_DARWIN=b12602` (sha256 in the
  script), `LLAMACPP_BUILD_LINUX=b11429` unchanged (travelblock's proven
  Vulkan build; bump it only after testing there).
  `LOCALLLM_LLAMA_FLAVOR=brew` keeps the Homebrew path (and unlinks a pinned
  archive so brew's binary serves); Intel Macs fall back to it.
- The wrapper's `server_bin()` prefers `LLAMA_SERVER`, then
  `~/.local/opt/llama.cpp/current/llama-server`, then PATH — so a brew
  `llama-server` left on PATH (klaus keeps its 0.9.0 keg) never decides
  which build serves. `status` and `config` print the build.
- Verified with the nightly on an M4 Pro before rollout: `--list-devices`
  shows `MTL0`, and every key the router preset writes still exists
  (`chat-template-kwargs`, `reasoning-effort`, `spec-type draft-mtp`,
  `models-preset`, `presence-penalty`, …). Rollout = `git -C ~/.gear pull
  && gear update localllm`, then `localllm stop` + `tmux new -d -s llm
  'localllm serve'`.

## Amendment 2026-11-21 — third alias slot + vision projectors (1.5.0)

- Router mode now carries up to three slots: `MODEL3_{HF_REPO,FILE,SHA256,ALIAS,ARGS}`
  mirror slot 2; router mode is on when `MODEL2_ALIAS` **or** `MODEL3_ALIAS` is
  set; slot 3 is pulled only when its alias is set (a stray file name never
  costs a 17 GB download). `MODEL{,2,3}_MMPROJ_FILE` + `_SHA256` name a
  multimodal projector from the slot's repo — pulled like a model, written as
  `mmproj = <path>` in that alias' section (single mode: `--mmproj <path>`
  instead of `--no-mmproj`).
- Why: Inkling 2 Mini (ggml-org `IQ4_NL`, 17.6 GB, vision) joins klaus next
  to the two Qwen aliases. `spec-type` stays in `[*]` (Qwen's MTP); the
  Inkling alias overrides it with `spec-type=none` in `MODEL3_ARGS` because
  the model has no MTP head. One model resident (`MODELS_MAX=1`) — 36 GB
  cannot hold both.
- Dry-run harness used for the change: fake `HOME`, `LOCALLLM_CONFIG`,
  `LOCALLLM_DATA_DIR` with empty model files and `LLAMA_SERVER` pointing at a
  stub that prints its args and the preset — exercises `pull` gating,
  `write_preset` and both exec paths with no download and no GPU.

## Amendment 2026-12-06 — slots 4-5, multi-part/subfolder GGUFs, b13032 (1.6.0)

- Router mode carries up to **five** slots: `MODEL4_*` / `MODEL5_*` mirror
  slot 3 (pulled only when their alias is set; own GGUF or slot 1's file;
  per-alias `MODEL4_ARGS` / `MODEL5_ARGS`; optional projectors). `router_mode`
  is on when any of `MODEL2…5_ALIAS` is set; `cmd_config` prints the slot
  lines through one `config_slot` helper.
- Multi-part GGUFs in repo subfolders (Unsloth's Qwen4-35B-A3B cuts live in
  `UD-IQ4_XS/…-00001-of-00002.gguf` + `-00002-of-00002.gguf`): every slot has
  `MODELn_HF_DIR` (the subfolder, URL only — files still land flat in the
  models dir, where llama-server finds the sibling parts by name) and
  `MODELn_SHARDS` (space-separated `file:sha256` tokens pulled from the same
  repo/dir after the model, verified like it). `pull_one` gained the optional
  DIR argument; projectors keep coming from the repo root.
- `LLAMACPP_BUILD_DARWIN` b12602 → **b13032** (2026-12-06): Qwen4's `qwen4exp`
  architecture merged 2026-12-03 (ggml-org/llama.cpp#33626, first release
  b12969). Linux pin unchanged (b11429, travelblock). Rollback pair kept in the
  commit message. Every key the klaus preset writes (`load-mode`,
  `lazy-mode`, `override-tensor`, `spec-draft-n-max`, `reasoning-effort`,
  `reasoning`, `presence-penalty`, `models-preset`) exists on both builds.
- Why: Qwen4-35B-A3B (3B active, vision, 1M context, MTP) joins klaus next to
  the Qwen3.8 pair and Inkling as `qwen4-35b-a3b-code` (reasoning off) and
  `qwen4-35b-a3b-think` (reasoning effort low — the Qwen4 template accepts
  off|low|high|xhigh, not medium). Slot 1 stays Qwen3.8 (load-on-startup).
- Dry-run harness (fake HOME + `LOCALLLM_CONFIG` + `LOCALLLM_DATA_DIR`, empty
  model files, a fake `curl` first in PATH that logs the URL, `LLAMA_SERVER`
  = a stub printing its args and the preset): five-slot preset, pull URLs with
  the subfolder, "present" short-circuits, a three-slot config rendering a
  preset byte-identical to 1.5.0's, single mode unchanged.

## Amendment 2026-12-06 — WIRED_LIMIT_MB: Metal wired-memory ceiling (1.6.1)

- New config key `WIRED_LIMIT_MB` (Darwin only, default empty). `serve` runs
  `sudo -n sysctl -w iogpu.wired_limit_mb=<N>` before exec when the current
  value differs (never lowers it); a failed sudo is a warning that prints the
  command, never a failed serve. `config` prints the live value and the wanted
  one. The sysctl does not survive a reboot — re-applying at every serve is the
  persistence, which matches how the Macs serve (on demand, after boot).
- Why: macOS caps Metal at ~75 % of RAM (36 GiB Mac → ~27 GiB). klaus's
  Qwen4-35B-A3B at a 500k context needs the 20.5 GB weights + ~5.4 GB of
  q8_0 KV (10 full-attention layers × 2 KV heads × 256) + projector + compute
  buffers resident, above that default. Bundle variable `wired_limit_mb`.

## Amendment 2026-12-11 — llama.cpp b13171 on Apple silicon (1.6.2)

- `LLAMACPP_BUILD_DARWIN` b13032 → **b13171** (2026-12-11), pin only; the
  wrapper is unchanged apart from its version.
- Why: on b13032 the Qwen tool-call parser (shared by Qwen3-Coder, Qwen3.5 and
  Qwen4) swallowed the next parameter into an empty-string argument. Measured
  on klaus with Qwen4-35B-A3B: an `edit_file` call meant to delete text came
  back with `new_string` = `</parameter>\n<parameter=path>\nsettings.py`,
  8 of 8. Fixed upstream by ggml-org/llama.cpp#33772 (merged 2026-12-07).
- Tried first without installing: the archive unpacked to a scratch directory
  and `LLAMA_SERVER=<scratch>/llama-server localllm serve` on minerva (the
  env override the wrapper already has). Every option the wrapper and the
  preset use exists under the same name in both builds. Result on b13171:
  empty-string arguments correct 12 of 12, Qwen4 at a 500k context loads as
  before (35 GB wired), 512 tok/s prompt reading and 54 tok/s generation with
  thinking on (MTP accepted 156 of 268 drafts), vision answers, Qwen3.8-27B and
  Inkling 2 Mini Unbound load and answer.
- Rollout: minerva 2026-12-11; klaus follows at its next
  `gear update gear localllm` (run `gear update gear` first — targets are
  reinstalled before gear pulls itself).

