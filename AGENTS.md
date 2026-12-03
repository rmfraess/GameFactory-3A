# AGENTS.md — GameFactory-3A (rmfraess fork)

Guide for coding agents **developing this framework**. For *using* it to generate a
game, stop here and read `agent_skills/setting_overview.md` instead — that file is
the game-generation entry point and routes to asset skills and engine API context.

Run every command from the repo root. Paths below are repo-relative.

## 1. Repository and fork

| Remote | Repo | Use |
|---|---|---|
| `origin` | `rmfraess/GameFactory-3A` | push here; topic branches, PRs |
| `upstream` | `OpenDCAI/GameFactory-3A` | source of truth; fetch only |

- Upstream takes work as GitHub PRs from fork topic branches (`Merge pull request #N from user/branch`). Do the same: topic branch on `origin`, PR to `upstream/main`.
- Fork `main` = `upstream/main` + fork-only docs (this file). Keep everything else on topic branches. Sync: `git fetch upstream && git merge upstream/main && git push origin main` (a merge commit, because fast-forward is no longer possible).
- Upstream PRs: branch from `upstream/main`, not fork `main`, so fork-only files stay out of them.
- Upstream churns most in motion/rigging (`operators/gen_motion/funcs/vibe_motion_utils/`), `agent_skills/asset_qa/motion/SKILL.md`, `agent_skills/game-feel/`, adapter tests, and both READMEs. Expect conflicts there; when upstream has moved or deleted a path, follow it and don't bring the old path back.
- Commit subjects: short and specific. `feat:`/`fix:`/`docs:`/`test:` prefixes (optionally scoped, e.g. `feat(three-js): …`) are common but not required.
- No CI, no CODEOWNERS, no root dependency manifest. You are the CI: run the checks in §5 yourself.

## 2. Architecture

```
models/<family>/<name>_model.py     L1  how to talk to one model (weights, device, API). No tasks, no paths.
operators/<task>/operator.py        L2  one task dict -> artifacts (+ funcs/ steps, metrics/). Gen*Operator.
pipeline/assets_gen/<task>/run.py   L3  argparse, ckpt resolution, JSONL batch, summaries. eval.py separate.
pipeline/code_gen/{gen_mechanic,gen_ui,playtest}/  packet-based code gen (prepare/finalize), no operators.
engine_adapters/<engine>/           Python client + native framework per engine (§4).
agent_skills/                       Markdown instructions consumed by agents AND by pipeline code (§6).
```

Rules (from `agent_skills/develop_harness/README.md` — read it plus the `*_require.md` contracts before touching L1–L3):

- Dependencies point **downward only**. The layers are wired together exactly once, in `run.py:make_operator()`. Models are injected into operators, never constructed by them.
- `run.py` exposes `load_*`, `make_operator`, `generate`, `run_from_jsonl`, `main`; tests import them by name, so don't rename them.
- Backend dispatch is explicit (`BACKENDS` dicts + lazy-import branches in `load_model()`), not plugin discovery. A new backend means changing the runner's loader, defaults and CLI choices, not the operator.
- Keep heavy imports (`torch`, etc.) inside functions so runners and tests stay importable on CPU.
- Back-compat: never remove or rename returned dict keys, and never change the meaning of an existing constructor argument. Legacy flat `output_dir=` mode must keep producing the old filenames.
- Don't swallow inference errors with `except Exception: pass`.
- Cloud models: reuse `models/common/cloud_api.py` (`CloudAPIClient`, `ResponseCache`) and follow R9 in `agent_skills/develop_harness/api_model_require.md`. Utility models subclass `models/tools/base.py:BaseToolModel`.

### Output paths

- `pipeline/common/paths.py` is the **only** place output paths are built: `test_data/outputs/<game_id>/<run_id>/{assets,mechanic,ui,pipeline,eval}/...`. Use `paths.task_output_dir / eval_output_dir / resolve_tasks_path / write_results_summary`.
- A new task kind is registered in all four tables there: `TASK_LAYER`, `TASK_INPUT_DIR`, `TASK_JSONL`, `TASK_COLLECT_JSONL`. Task-kind strings drop the `gen_` prefix (`gen_tpose_image` → `tpose`).
- `AAAGF_OUTPUT_ROOT` relocates helper-built outputs. Point it at scratch for experiments. Known hard-coded exceptions it does *not* relocate: `operators/gen_3d_scene/funcs/terrain_code_edit.py` (`test_data/outputs/greybox_scenes`) and `test/test_3d_object_compose.py` (`test_data/outputs/compose_demo`).
- `test_data/outputs/**` is git-ignored except README/`.gitkeep`. Never commit generated artifacts.

### Adding an asset task (checklist)

1. Register the kind in `paths.py` (the four tables).
2. Model wrapper per `model_require.md` (reference: `models/gen_3d_object/trellis_2_model.py`; tool model: `models/tools/image_matting/rmbg_model.py`).
3. Operator + `funcs/` (one pure step per file) + `metrics.evaluate()` per `operatar_require.md` (filename really is misspelled). Reference: `operators/gen_tpose_image/`.
4. `run.py` copied from `pipeline/assets_gen/gen_3d_object/run.py`; `eval.py` scores existing artifacts only.
5. Task lines in both `test_data/test_samples/<game>/<TaskDir>/<kind>_tasks.jsonl` and `<kind>_collect.jsonl` (every line needs `game_id`, `task_id`).
6. Stub in `test/harness/stubs.py` (`STUB_OPERATOR_KWARGS`, `OPERATOR_LOCATION`), then run the smoke harness for the new kind (§5).

## 3. Environments and credentials

There is no single environment. Every capability has its own, set up by `scripts/asset_env_setup/<area>/`:

| Area | Env | Notes |
|---|---|---|
| Cloud APIs (Tripo, Meshy, Seedream, Seedance, Seed Audio, MiniMax) | current Python, or `--conda` → `aaagf_api` (3.10) | `cloud_api_install.sh`; no GPU |
| T-pose (Qwen Image Edit + RMBG/Depth Anything) | conda `qwen_image` (3.10, cu124) | weights download on first use |
| 3D object TRELLIS.2 | conda `trellis2` (3.10, torch 2.6 cu124) | **Linux-only in practice** (apt, `/tmp`, CUDA paths); builds native exts and writes Eigen into the checkout (git-ignored) |
| Motion | `gamefactory3a-{puppeteer,momask,retarget-bpy}` | `gen_motion/install.sh` is **Linux-only** (Windows → WSL2); source `runtime_env.sh` before running |
| CG video MiniMax H3 local | current Python + pinned ComfyUI under `.models/src/ComfyUI` | lazy weight download |
| 3D scene | none provided | WorldMirror/WorldPlay need an external `HY_WORLDPLAY_REPO` + weights |

- API keys come from env vars only, read lazily on first call: `TRIPO_API_KEY`, `MESHY_API_KEY`, `ARK_API_KEY` (Seedream + Seedance), `SEED_AUDIO_API_KEY`, `MINIMAX_API_KEY`, `TOKENHUB_API_KEY` (motion). Never write keys into the repo. `.gitignore` covers only the exact name `.env`, not `.env.local` or `*.env`.
- Response cache dir: `AAAGF_API_CACHE` for 3D object and audio, but **`GAMEFACTORY3A_API_CACHE` for CG video**. That inconsistency exists in upstream; don't "fix" one side silently.
- Paid generation (any cloud backend, `--real`, `AAAGF_RUN_SEEDREAM_LIVE=1`) costs money: get the user's approval first.
- Meshy/Tripo recovery: pass a stable `--cache-dir` and rerun the identical request to resume. Don't delete `pending/*.json` records unless you mean to authorize a resubmit. See `docs/{meshy,tripo}-task-recovery.md`.

## 4. Engine adapters

- One public Python client per engine: `UEClient`, `UnityClient`, `GodotClient`, `ThreeClient` (contract `v1`, shared namespaces `project, build, testing, plugin, assets, animation, bindings, reflection, world, runtime, observe`, plus `playtest`). Every operation returns `{ok, operation, artifacts, diagnostics, warnings, errors, payload}`. Blender has a smaller facade. Import from the engine subpackage (`engine_adapters/__init__.py` is empty). Contract doc: `engine_adapters/README.md`.
- Native frameworks: UE `ue5/plugin/A3GamePlayable` (C++), Unity `unity3d/plugin/A3GameRuntime` (C# package), Godot `godot/plugin/A3GamePlayable` (GDScript addon), three.js `three_js/plugin/A3GamePlayable` (`@a3game/playable`, ESM). Generated gameplay goes into project-local code that extends the framework; it never edits the framework or depends on `examples/`.
- `browser_serving/` is a streaming gateway (`EngineBackend` protocol), not a gameplay engine.
- Engine versions are **not pinned repo-wide**: UE 5.4 (inventory) / 5.7 (import verified); Unity 2021.3 (package) to 6000.5; Godot 4.x (installer default 4.5.1); three 0.185 / Node 20 / Vite 6; Blender 4.5–5.0.
- Pipeline code goes through the clients. Native commands (Build.bat, `Unity -batchmode`, `godot4 --headless`) are for debugging, and exit code 0 alone proves nothing: check the reports (e.g. Blender `demo_outputs/report.json`, Godot import evidence).
- Asset import CLI: `python scripts/import_generated_asset.py --engine both|all --summary <*_results_summary.json>` (`both` = UE+Unity; three.js is never included).
- Style: match the file you're in. Python: 4 spaces, `from __future__ import annotations`, `pathlib`, explicit UTF-8. JS: ESM, 2 spaces, single quotes. C#: Allman braces, PascalCase. GDScript: tabs, typed, `snake_case`. UE C++: `Public/`/`Private/`, Unreal naming.
- Don't hand-edit: `node_modules/`, npm lockfiles (regenerate them with `npm`), `.godot/`, signed Godot export manifests. Keep tracked Godot `.uid`/`.import` sidecars.

## 5. Verification

The framework is `unittest` plus standalone scripts. No pytest config or markers, and pytest isn't required. **Don't run blanket `unittest discover`**: it pulls in GPU/paid suites.

CPU minimum deps: `pillow numpy "scipy<1.17" requests trimesh networkx` (Python 3.12 verified). Use a throwaway venv outside the repo.
- `develop_harness/README.md` says pillow/numpy/scipy are enough. That's wrong: 3d_object/3d_scene stubs also need `trimesh` + `networkx`.
- scipy 1.18 breaks motion (`Rotation.from_euler` ValueError, 19 errors in `test_vibe_motion`/`test_gen_motion`). 1.16.3 passes, 1.17 is untested. An unpinned upstream bug, worth an upstream PR.

Offline checks to run before any PR touching L1–L3:

```bash
AAAGF_OUTPUT_ROOT=<scratch> python test/harness/smoke.py            # all 6 stubbed kinds, CPU, seconds
AAAGF_OUTPUT_ROOT=<scratch> python test/harness/smoke.py --kind <k> # one kind; --keep to inspect
python -m unittest test.test_api_3d_object test.test_api_audio test.test_api_gen_tpose_image \
                   test.test_meshy_recovery test.test_tripo_recovery
python -m unittest test.test_browser_serving_cg_video test.test_three_realism_world \
                   test.test_ue5_playtest_input test.vfx_test.test_vfx_adapters
python -m unittest test.test_3d_scene_code test.test_vibe_motion test.test_vibe_rigging test.test_gen_motion  # CPU, slow
```

- `smoke.py --backend tripo|seedream` selects a **stub**, not the live API.
- Godot suites (`test.test_godot_adapter`, `test.test_godot_installer`) assume POSIX: on Windows they fail en masse (`WinError 193`, because the fake `godot4` is a shell script, plus 8.3 short-path mismatches). Run them under WSL/Linux. Real-engine checks need `A3GAME_TEST_GODOT_EXECUTABLE`.
- three.js: `cd engine_adapters/three_js/plugin/A3GamePlayable && npm ci && npm test` (Vitest; doesn't prove WebGL; use a browser playtest for that). Browser serving: `node engine_adapters/browser_serving/examples/BrowserPlayExample/tests/browser_play.test.js`.
- GPU/weights/paid suites (`test/test_3d_object_gen.py`, `test_gen_tpose_image.py`, `test_audio_gen.py`, `test_cg_video_gen.py`, `test_3D_scene_gen.py` with `AAAGF_RUN_GPU_TESTS=1`, `test_motion_cloud.py --real`) only run with explicit intent. `test_3d_object_gen.py` asserts 2 tasks but the collect JSONL has 29, so it's stale.
- `pipeline/assets_gen/gen_3d_scene/run.py --help` needs Pillow (top-level import via `world_play_model`).
- Layering lint: `grep -rn "outputs/" operators/ models/` should only hit docstrings. The one real offender today is `terrain_code_edit.py`.

## 6. agent_skills/ is code-adjacent

Skills aren't just prose: pipeline code loads them by exact path. If you move or rename any of these, update both sides in the same change:

- `pipeline/code_gen/gen_mechanic/packet.py` ↔ `agent_skills/code_gen/mechanic/game_generation.md` + `prompts/{system,task,repair}.md`; same pattern for `gen_ui/packet.py` ↔ `agent_skills/code_gen/ui/`.
- `pipeline/common/code_mapping.py` resolves `agent_skills/engine_context/*_api.md` and adapter examples. Its packet gate enables only UE5, Unity and Godot for mechanic/UI.
- `test/vfx_test/test_vfx_adapters.py` → `agent_skills/engine_context/create-vfx-effects/SKILL.md`; `three_js/.../tests/camera-view.spec.js` → the game-feel camera guide.
- Asset `SKILL.md` files reference `scripts/asset_env_setup/`, operator `funcs/`, and test paths. `grep -rn "<old path>" agent_skills engine_adapters test pipeline` before any move.
- Format is mixed: only some `SKILL.md` have YAML frontmatter. Follow the neighbouring file; don't mass-normalize.
- Known stale links upstream (fix only via upstream PR): `agent_skills/asset_qa/motion_gen_skills.md` (cited by `engine_adapters/blender/README.md`, `three_js/examples/motion-vfx-example/README.md`), `z_other_serve_func.md` in `ue5/MIGRATION_INVENTORY.md`.
- `README.md` and `README_zh.md` are kept in parallel. Edit both.
- `docs/GameFactory3A-GameBench/` describes a separate benchmark repo; its `scripts/eval/` paths don't exist here.

## 7. Hygiene

- No `.gitattributes`. The index mixes LF/CRLF and Windows checkouts use `core.autocrlf=true`. Don't reformat or EOL-normalize files you aren't changing.
- `third_party/<repo>/` holds external clones (git-ignored, keep their licenses). Don't edit them in place or commit them.
- Weights (`*.ckpt, *.safetensors, *.bin, *.pth`, `.models/`) and heavy media (`*.mp4, *.glb, *.fbx, *.obj`…) are ignored, except benchmark `ref_*`/`source_motions`/`target_skeletons` samples. No LFS.
- Machine paths in docs (`D:\UE\UE_5.4`, user-profile paths in `MIGRATION_INVENTORY.md`) are examples. Don't add new absolute paths; use args/env (`A3GAME_*`, `A3GF_*`, `*_CKPT`).
- Leave nothing behind: scratch outputs, venvs, `__pycache__`, and engine caches stay outside the repo or get cleaned up.
