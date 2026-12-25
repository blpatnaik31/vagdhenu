# Vagdhenu (public fork)

Sanskrit chant text-to-speech: inference, demo and training code. This is a fork of another author's project.

## Where things are
| Path | Contents | Read first |
|---|---|---|
| `src/` | Text frontend, meter detection, renderers, `reference_bank/` | `prep_text.py`, `render_core.py` |
| `demo/` | Gradio app and server | `demo/README.md` |
| `training/` | Data preparation and fine-tuning scripts | |
| `scripts/` | Environment setup and weight download | |
| `docs/` | Project page and technical report | the relevant section of `docs/TECH_REPORT.md` |

## Find code with the knowledge graph first
For questions about how code works or what uses it, check the local graph before opening files:
- `~/GitHub/graphify/.venv/bin/graphify query "vagdhenu <topic or symbol>" --graph ~/GitHub/graphify-out/graph.json --budget 800`
- `~/GitHub/graphify/.venv/bin/graphify affected "detect_meter_key" --graph ~/GitHub/graphify-out/graph.json` (what uses a symbol; `explain` describes it)

One graph call is usually enough. Then read only the lines it points to, not whole files. Results can include other projects; ignore those. For an exact name or text match, plain `grep` is fine.
The graph can be out of date: trust the source, and use `grep` for files changed recently. Refresh it after larger changes with `cd ~/GitHub && GRAPHIFY_VIZ_NODE_LIMIT=20000 graphify/.venv/bin/graphify update .` If the graph is missing, search normally.

## Commands (neither run here: they need Python 3.10, a CUDA 12.1 GPU and downloads)
- Setup: `bash scripts/setup.sh` (installs packages and downloads weights to `models/`).
- Render: `python src/render.py --shard examples/sample_shard.json --results /tmp/res.json --outdir out`
- There are no tests or CI.

## Rules
- Keep the pinned versions and the IndicF5 commit in `requirements.txt` and `demo/requirements.txt`; test any bump on a GPU before merging.
- `src/render_core.py` holds helpers copied from `src/render.py`, the frozen batch path. When changing one, check the other.
- `src/render_production.py` has a `<PROD>` placeholder path and does not run as is.
- `.wav` files are ignored except `src/reference_bank/`. Don't commit model weights.
- `README.md` lists a `pipeline/` folder that isn't in this repo.

## Git
- Run `git fetch` first and branch from `origin/main`. Stage files by name, never `git add -A`.
- Commit, push, open a PR or merge only when asked. Never force-push.
- PRs go to the fork: `gh pr create --repo blpatnaik31/vagdhenu`. Without `--repo` it may target the original repo.

## Keep sessions small
- One change per session.
- Don't load audio files or all of `docs/TECH_REPORT.md`; search for the section.
