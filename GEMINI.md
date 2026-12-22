# GEMINI.md — Canonical AI Agent & Gemini CLI Context (`WORLD-OF-METARANG/assets-3d-models`)

> **Audit Baseline:** `AUDIT-v2026.12.19-R3` · **Baseline SHA:** `d777125652905c296981bf145a59dcf4d2b540c7` (`origin/main`)  
> **4D Taxonomy:** `REPO-030` · `3d-spatial-unity` · `Spatial-Unity-GIS` · `Tier-2-Core-Domain` · Readiness `91%`

## 1. Repository Role, Stack & Cross-Repo Topology
- **Repository:** `WORLD-OF-METARANG/assets-3d-models` (`Model3d-Metaverse-Rang (MR-3D-EXEC-V5.0)`, `Dual (CC BY-NC-SA 4.0 + 3DMeta-Shop Commercial)`)
- **Primary Stack:** Python 3.12 (Pillow >=10.0.0, Tkinter GUI, PyInstaller), glTF 2.0 / GLB Binary Parser, CIELAB Delta-E Color Auditor, 12-Category JSON Schema Plugin Registry, HMAC-SHA256 Webhook Dispatcher to shop-3d-api, Git LFS (<=100MB)
- **Footprint:** `41` tracked files, `1,432` non-test code LOC, `35` exported symbols, `0` test/selftest files (0 automated pytest/unittest tests (`0` test files); all 9 Python scripts (`1,432` LOC) pass `python3 -m py_compile` with `0` syntax errors, and `analyze_3d_model.py --help` / `deploy_webhook.py --help` exit `0`.).
- **Key Entrypoints:** `scripts/analyze_3d_model.py`, `scripts/deploy_webhook.py`, `scripts/generate_catalog.py`, `scripts/validators/avatar.py`, `scripts/validators/building.py`, `scripts/validators/vehicle.py`, `scripts/validators/generic.py`, `tools/metarang_3d_tester_gui.py`, `schemas/category-registry.json`, `schemas/derivative-config.schema.json`
- **Atomic-Lock Peers:** `world-3d-client`, `shop-3d-api`, `shop-3d-web`, `ci-actions`
- **Mapped Bale Working Group:** `repo:assets-3d-models (team_chat_id: 4478637823, github-bale-router/kv-seed.json)`

## 2. Active Security, Architecture & CI Guardrails (Do Not Regress)
- **`SEC-A3D-01` (HIGH) — `schemas/category-registry.json:175-270; scripts/validators/`:** `schemas/category-registry.json` declares dedicated validator module paths (`scripts/validators/wearable.py`, `urban_prop.py`, `interior_decor.py`, `foliage_nature.py`, `tech_gadget.py`, `art_sculpture.py`, `modular_kit.py`, `animation_pack.py`, `environment_vfx.py`) that do not exist on disk; runtime silently routes them to `scripts/validators/generic.py`.
- **`SEC-A3D-02` (HIGH) — `scripts/analyze_3d_model.py:340-356`:** `inspect_textures()` whitelists `.ktx2`, `.exr`, and `.hdr` in `valid_exts`, but line 349 only decodes dimensions via Pillow for `.png/.jpg/.jpeg/.webp`. Consequently, `.ktx2` textures bypass resolution caps (`max_dim` stays `0` -> `N/A`) and 7-tier Basis Universal/UASTC/ETC1S header verification.
- **`SEC-A3D-03` (HIGH) — `scripts/deploy_webhook.py:37,65,68; scripts/apply-branch-protection.sh:4-5`:** `send_webhook()` passes `THREEDMETA_WEBHOOK_URL` directly to `urllib.request.urlopen()` without enforcing `https://` scheme or host allowlist (SSRF / `file://` scheme risk in misconfigured environments); `apply-branch-protection.sh:4-5` and `deploy_webhook.py:65` still default to legacy `iranpsc/Model3d-Metaverse-Rang`.
- **`SEC-A3D-04` (MEDIUM) — `requirements.txt:1; .github/workflows/metarang-core.yml:16-36; scripts/generate_catalog.py`:** Zero unit tests cover GLB binary parsing, Delta-E color tolerances, validator plugins, or webhook HMAC signatures; `generate_catalog.py` lacks `--help`/`argparse` guards (executing write side effects immediately on `--help`); `.github/workflows/metarang-core.yml` sets `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`.

## 3. Mandatory Verification & Issue-First Governance Workflow
- **No Direct Main Commits:** Every change requires an approved `WORLD-OF-METARANG/task-hub` `Task-UID`, DCO sign-off (`git commit -s`), valid `Citizen-ID` (`HM-\d{4,10}`), and `Closes WORLD-OF-METARANG/assets-3d-models#<issue>` in the 4-section bilingual PR template.
- **Mandatory Local Verification Commands:**
  ```bash
python3 -m py_compile scripts/analyze_3d_model.py scripts/deploy_webhook.py scripts/generate_catalog.py scripts/validators/*.py tools/metarang_3d_tester_gui.py
python3 -m json.tool schemas/category-registry.json > /dev/null
python3 -m json.tool schemas/derivative-config.schema.json > /dev/null
python3 scripts/analyze_3d_model.py --help
  ```
- **Zero-Override Invariants:** Enforce strict `LF` line endings, 40-char Commit SHA pinning for third-party GitHub Actions, sequential AI queueing (`ai-spec-gate.needs: [governance, security-gate]`), zero hardcoded secrets/tokens, and zero inline scanner bypass directives.
- **7-Language Parity & Task Handoff:** Keep root `README.md` synchronized with `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` (`dir="rtl"` for `fa`/`ar`, `dir="ltr"` for others) and record every deliverable in bilingual `docs/tasks/<TASK-UID>/README.md`.

## 4. Autonomous Gemini CLI & Edge MCP Tooling
- Inspect `code-graph/snapshots/repos/assets-3d-models.symbols.json` and query `get_repo_evidence_pack("assets-3d-models")` on `audit-engine/mcp/polyrepo-stdio-server.mjs` or `dev_get_repo_topology_impact` on `ai-mcp-server` (`/mcp/dev`) before changing any contract, spatial protocol, or asset schema.

---

<!-- METARANG-GOV-GRAPH:START -->
## Live Governance Graph & Agent Preflight (`v2.3.0`)
- **Preflight CLI:** `python3 ../task-hub/scripts/metarang_preflight.py --repos assets-3d-models --format markdown --live-leases`
- **Edge MCP Tool:** `metarang_get_live_governance_context({ "repos": ["assets-3d-models"] })`
- **Living Constitution:** [`governance-constitution.json`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json) (`v2.3.0` · `AE-MOD-01`, `AE-HC-02`, `GOV-STAGE-11`, `GOV-RCA-12`)
- **GOV-STAGE-11 Branch Rule:** Non-Dokploy repository (`dokploy_stage_enabled: false`): open DCO-signed PRs directly against `main` with `ci-actions@v2` gates.
- **Upstream Providers:** `ci-actions` · **Downstream `LOCKSTEP` Consumers:** `ci-actions`
- **Cataloged `ALG-*` Guards (`CG-ALGO-01`):** `ALG-GIS-04` ([registry](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json))
- **Local Verification Commands:** `ci-actions@v2 declarative validation (assets-3d-glb)`
- **Master Google Sheet (10 Live Commenter Tabs):** [Discussions_Queue](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [Repo_Registry](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [Issues_Queue](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [Dashboard_Summary](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [Repo_Readmes_Master](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [Org_Audit_Snapshots](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [Contributors_Master](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [Forensic_Bugs_Tracker](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [Historical_Tasks_Catalog](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [Core_Algorithms_Registry](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
