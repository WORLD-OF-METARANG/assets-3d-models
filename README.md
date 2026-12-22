<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:34:06Z | 4346139ca0da -->
<div itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / assets-3d-models" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/assets-3d-models" />
  <meta itemprop="programmingLanguage" content="Python 3.12 (Pillow, Tkinter), glTF 2.0 / GLB, JSON Schema, HMAC-SHA256 Webhook, Git LFS" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="en-US" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Official Languages (7/7):** [English](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.ja.md)

> **Architectural Role (`3d-spatial-unity` · `REPO-030`):** [!IMPORTANT] Dual-License Policy (Public Repository + Exclusive Commercial Protection): This repository is maintained as Public so 3D artists, developers, and trainees can download, inspect, fork, and contribute model...
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / assets-3d-models` (`MR-3D-EXEC-V5.0` 12-Category 3D Asset GitOps & Validation Pipeline)

Official **`MR-3D-EXEC-V5.0`** GitOps 3D Asset Factory & Automated Contract Validator for **World of MetaRang** & Ariana Island (`41` tracked files, `9` Python modules / `1,432` LOC, `35` indexed symbols, `12` specialized YAML Issue Forms). Validates binary GLB/glTF 2.0 polygon budgets, real-world meter dimensions, Ready Player Me humanoid rigs, 10 Unity 6 vehicle node hierarchies, CIELAB `Delta-E` render color tolerances, Git LFS packaging (`<=100MB`), offline Windows Tkinter GUI testing, catalog generation, and `HMAC-SHA256` signed webhook deployment (`X-MetaRang-Signature-256`) into `WORLD-OF-METARANG/shop-3d-api`.

> **Security & Public Repository Notice: Never commit production credentials, signing keys, TLS private keys, `.env` secrets, or unencrypted tokens to public branches, issues, or Pull Requests. Report vulnerabilities confidentially per `SECURITY.md`.**

---

## 1. Architectural Role & 4D Governance Taxonomy

Official **`MR-3D-EXEC-V5.0`** GitOps 3D Asset Factory & Automated Contract Validator for **World of MetaRang** & Ariana Island (`41` tracked files, `9` Python modules / `1,432` LOC, `35` indexed symbols, `12` specialized YAML Issue Forms). Validates binary GLB/glTF 2.0 polygon budgets, real-world meter dimensions, Ready Player Me humanoid rigs, 10 Unity 6 vehicle node hierarchies, CIELAB `Delta-E` render color tolerances, Git LFS packaging (`<=100MB`), offline Windows Tkinter GUI testing, catalog generation, and `HMAC-SHA256` signed webhook deployment (`X-MetaRang-Signature-256`) into `WORLD-OF-METARANG/shop-3d-api`.

| Governance Dimension | Verified Ground-Truth Value | Canonical Reference |
| :--- | :--- | :--- |
| **Repository ID & Package** | `REPO-030` · `WORLD-OF-METARANG/assets-3d-models` · `Model3d-Metaverse-Rang` (`MR-3D-EXEC-V5.0`, v`5.0.0`) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 1 — Science Branch** | `3d-spatial-unity` (3D Spatial World, Unity 6 & 3D Asset Pipeline) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 2 — Execution Plane** | Spatial-Unity-GIS (`python-glb-validator-gitops-lfs`) | `repo-topology/topology/repos.json` |
| **Dimension 3 — Criticality Tier** | `Tier-2-Core-Domain` | `executive-specs/architecture/org-40-taxonomy.json` |
| **Dimension 4 — Audit Version & Readiness** | `AUDIT-v2026.12.19-R3` · **`91%`** | `audit-engine` Forensic Vault |
| **Baseline Commit SHA (`origin/main`)** | `d777125652905c296981bf145a59dcf4d2b540c7` | `git rev-parse origin/main` |
| **Codebase Footprint** | **`41`** tracked files · **`9`** non-test modules (`1,432` LOC) · **`0`** test/selftest files | Direct AST & Git scan of `origin/main` |
| **Exported Public Symbols** | **`35`** indexed AST / protocol / workflow symbols | `code-graph/snapshots/repos/assets-3d-models.symbols.json` |
| **License & Ownership** | `Dual (CC BY-NC-SA 4.0 + 3DMeta-Shop Commercial)` · CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **Atomic-Lock Peers** | `world-3d-client`, `shop-3d-api`, `shop-3d-web`, `ci-actions` | Cross-repo dependency mesh |
| **Primary Domains & Bale Group** | `api.model3d.ir`, `3d.metarang.com`, `world.metarang.com` · `repo:assets-3d-models` (`team_chat_id: 4478637823`) | `github-bale-router/kv-seed.json` |

---

## 2. Cross-Repository Architecture & Execution Topology

### 2.1 Cross-Repository Dependency & Blast-Radius Flowchart

```mermaid
flowchart LR
    ART["3D Artist / Blender / Substance"] -->|"PR + Git LFS (<=100MB .glb/.ktx2)"| REPO["assets-3d-models (MR-3D-EXEC-V5.0)"]
    REPO -->|"ci-actions@v2 gate-3d-v5-analysis"| ANA["scripts/analyze_3d_model.py + validators/*"]
    ANA -->|"schemas/category-registry.json"| REG["12-Category Plugin Registry"]
    REPO -->|"HMAC-SHA256 X-MetaRang-Signature-256"| SHOP["shop-3d-api (3DMeta-Shop Marketplace)"]
    SHOP -->|"Published Catalog & Licenses"| WEB["shop-3d-web"]
    REPO -->|"Unity 6 Prefabs & GLB/KTX2"| CLI["world-3d-client (Unity 6000.2.6f2)"]
```

### 2.2 Spatial Runtime & Governance Interaction Sequence

```mermaid
sequenceDiagram
    participant Artist as 3D Artist (Citizen)
    participant CI as ci-actions@v2 (gate-3d-v5-analysis)
    participant Analyzer as analyze_3d_model.py
    participant Webhook as deploy_webhook.py
    participant Shop as shop-3d-api (Laravel 13)
    Artist->>CI: Open PR with model.glb + textures/ + renders/
    CI->>Analyzer: Run GLB geometry, CIELAB Delta-E & category plugin checks
    Analyzer-->>CI: PASS/FAIL Markdown report + product-detail.json
    CI->>Webhook: On merge to main, dispatch model.published (HMAC-SHA256 + commit_sha)
    Webhook->>Shop: POST THREEDMETA_WEBHOOK_URL (3x exponential backoff)
    Shop-->>Webhook: HTTP 200 OK (Marketplace SKU synchronized)
```

---

## 3. Codebase Anatomy & Complete Exported Symbols Matrix

### 3.1 Verified Repository Directory Layout

```text
assets-3d-models/
├── 01-investors-assets/             # Tier 1: Investor & Strategic Partner 3D Models
├── 02-companies-holdings/           # Tier 2: Corporate & Branded Spaces
├── 03-citizen-creations/            # Tier 3: Citizen UGC Submissions
├── 04-metarang-core-assets/         # Tier 4: Core MetaRang Infrastructure Models
├── 05-forked-developments/          # Tier 5: Self-Initiated Derivative Variants
├── schemas/
│   ├── category-registry.json       # 12 Asset Categories + 10 Unity 6 Vehicle Subtypes
│   └── derivative-config.schema.json# JSON Schema Draft 2020-12 for derivative pricing/refs
├── scripts/
│   ├── analyze_3d_model.py          # 686-LOC GLB/glTF parser, CIELAB Delta-E & texture auditor
│   ├── deploy_webhook.py            # HMAC-SHA256 signed 3x retry dispatcher to shop-3d-api
│   ├── generate_catalog.py          # Builds catalog/catalog.json & catalog/CATALOG.md
│   ├── validators/                  # avatar.py, building.py, vehicle.py, generic.py
│   ├── apply-branch-protection.sh   # Zero-Override main branch protection script
│   └── build-windows-exe.ps1        # PyInstaller packaging for MetaRang-3D-Tester-V5.exe
├── tools/metarang_3d_tester_gui.py  # Offline desktop Tkinter validator GUI for 3D artists
├── catalog/                         # catalog.json & CATALOG.md
├── .gitattributes                   # Git LFS tracking (.glb/.gltf/.bin/.fbx/.blend/.ktx2/.png/.jpg/.webp/.exr/.hdr)
└── .github/ISSUE_TEMPLATE/          # 12 specialized category YAML forms (01-building..12-environment-vfx)
```

### 3.2 Exported Symbols & Protocol Surface (AST Ground-Truth)

Full `35`-symbol snapshot is archived in `WORLD-OF-METARANG/code-graph/snapshots/repos/assets-3d-models.symbols.json`:

| Symbol / Service | Kind | Source File & Line |
| :--- | :--- | :--- |
| `MetaRang Unified Governance & CI` | `workflow` | `.github/workflows/metarang-core.yml:5` |
| `load_category_registry` | `function` | `scripts/analyze_3d_model.py:47` |
| `normalize_text` | `function` | `scripts/analyze_3d_model.py:59` |
| `parse_numeric_spec` | `function` | `scripts/analyze_3d_model.py:68` |
| `parse_single_int` | `function` | `scripts/analyze_3d_model.py:84` |
| `parse_hex_list` | `function` | `scripts/analyze_3d_model.py:93` |
| `parse_texture_specs` | `function` | `scripts/analyze_3d_model.py:101` |
| `fetch_github_issue` | `function` | `scripts/analyze_3d_model.py:120` |
| `detect_asset_type_from_labels` | `function` | `scripts/analyze_3d_model.py:137` |
| `parse_issue_body` | `function` | `scripts/analyze_3d_model.py:155` |
| `load_gltf_json` | `function` | `scripts/analyze_3d_model.py:200` |
| `inspect_gltf` | `function` | `scripts/analyze_3d_model.py:215` |
| `hex_to_rgb` | `function` | `scripts/analyze_3d_model.py:289` |
| `rgb_to_lab` | `function` | `scripts/analyze_3d_model.py:294` |
| `delta_e` | `function` | `scripts/analyze_3d_model.py:311` |
| `extract_colors_from_renders` | `function` | `scripts/analyze_3d_model.py:317` |
| `inspect_textures` | `function` | `scripts/analyze_3d_model.py:340` |
| `resolve_citizen_identity` | `function` | `scripts/analyze_3d_model.py:359` |
| `check_with_tolerance` | `function` | `scripts/analyze_3d_model.py:376` |
| `analyze_model_directory` | `function` | `scripts/analyze_3d_model.py:380` |
| `render_markdown_report` | `function` | `scripts/analyze_3d_model.py:605` |
| `main` | `function` | `scripts/analyze_3d_model.py:634` |
| `send_webhook` | `function` | `scripts/deploy_webhook.py:23` |
| `main` | `function` | `scripts/deploy_webhook.py:61` |
| `load_json_safe` | `function` | `scripts/generate_catalog.py:28` |

---

## 4. Contracts, Protocols & Cross-Repo Bindings Verification

### 4.1 Cross-Repository Contract Verification Matrix

| Peer Repository / Contract | Protocol / Interface | Audit Verification Status |
| :--- | :--- | :--- |
| `shop-3d-api` | `deploy_webhook.py` (`X-MetaRang-Signature-256`, `X-MetaRang-Idempotency-Key`, `schema 5.0.0`) | VERIFIED (HTTPS allowlist hardening queued in `MR-A3D-02`) |
| `world-3d-client` | Unity 6 vehicle node names (`Wheel_FL..RR`, `SteeringWheel`, `Rotor_Main`) & RPM avatar bones | VERIFIED (KTX2 binary header check queued in `MR-A3D-01`) |
| `schemas/category-registry.json` | 12-Category validator plugin mapping | DRIFT (`SEC-A3D-01`: 9 categories reference uncreated modules routed to `generic.py`) |
| `ci-actions@v2` | `domain-pr-gates / gate-3d-v5-analysis` | VERIFIED (`analyze_3d_model.py` + `requirements.txt` Pillow `>=10.0.0`) |

### 4.2 Canonical Integration & Protocol Usage Snippet

```python
# scripts/analyze_3d_model.py & scripts/deploy_webhook.py (MR-3D-EXEC-V5.0)
# Local pre-PR validation of a 3D model directory against its linked GitHub Issue contract:
#   python3 scripts/analyze_3d_model.py \
#     --model-dir 01-investors-assets/BN-1000/ariana-lighthouse/v1 \
#     --issue-url https://github.com/WORLD-OF-METARANG/assets-3d-models/issues/15
#
# Signed webhook dispatch (performed post-merge by CI):
#   THREEDMETA_WEBHOOK_URL=https://api.model3d.ir/api/webhooks/github-3d \
#   THREEDMETA_WEBHOOK_SECRET=<hmac-secret> \
#   python3 scripts/deploy_webhook.py --model-dir <path> --commit-sha <sha>
```

---

## 5. Exact Install, Sync, Build & Local Verification Commands

```bash
# 1. Install Python 3.12 dependency
python3 -m pip install -r requirements.txt

# 2. Compile-check all 9 Python scripts & validate both JSON Schemas
python3 -m py_compile scripts/analyze_3d_model.py scripts/deploy_webhook.py   scripts/generate_catalog.py scripts/validators/*.py tools/metarang_3d_tester_gui.py
python3 -m json.tool schemas/category-registry.json > /dev/null
python3 -m json.tool schemas/derivative-config.schema.json > /dev/null

# 3. Inspect CLI usage (offline GUI launches via python3 tools/metarang_3d_tester_gui.py)
python3 scripts/analyze_3d_model.py --help
python3 scripts/deploy_webhook.py --help
```

---

## 6. Environment, Build Targets & Runtime Configuration Matrix

| Config Key / Target | Scope / Plane | Operational Role & Security Boundary |
| :--- | :--- | :--- |
| `THREEDMETA_WEBHOOK_URL` | Deploy Webhook | HTTPS endpoint in `shop-3d-api` receiving `model.published` JSON payloads (must enforce `https://`). |
| `THREEDMETA_WEBHOOK_SECRET` | HMAC-SHA256 Signing | Shared secret generating `X-MetaRang-Signature-256: sha256=<hex>` header. |
| `GITHUB_TOKEN` | Issue Spec Fetch | Optional Bearer token for `fetch_github_issue()` API calls in `analyze_3d_model.py`. |
| `GITHUB_REPOSITORY` | Webhook Payload | Repository slug (`WORLD-OF-METARANG/assets-3d-models`; default still legacy `iranpsc/...` per `SEC-A3D-03`). |
| `Git LFS (.gitattributes)` | Binary Storage | Tracks `.glb/.gltf/.bin/.fbx/.blend/.ktx2/.png/.jpg/.jpeg/.webp/.exr/.hdr` (`<=100MB` max package). |

---

## 7. Zero-Override 4-Gate `ci-actions@v2` Governance & Active Audit Findings

### 7.1 Four Mandatory Zero-Override CI/CD Hard Gates

| Hard Gate | Reusable Workflow (`ci-actions@v2`) | Deterministic Enforcement Scope |
| :--- | :--- | :--- |
| Gate 1: `governance` | `reusable-pr-governance.yml@v2` | Validates Conventional Commit PR title, `Signed-off-by` DCO commit footer, `Citizen-ID` (`HM-\d{4,10}`), `Task-UID`, and `Closes WORLD-OF-METARANG/<repo>#<num>` linkage. |
| Gate 2: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` & `reusable-domain-pr-gates.yml@v2` | Runs stack detection, JSON/YAML/schema validation, native unit/selftest suites, and 3D v5 asset analysis gates (`gate-3d-v5-analysis`) with strict LF line endings. |
| Gate 3: `security-gate` | `reusable-security-gate.yml@v2` | Executes Gitleaks secret scanning, Semgrep SAST, Trivy dependency/CVE scanning, 40-char Action SHA pinning enforcement, and AI Red-Team review under Zero-Override policy. |
| Gate 4: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | Audits line-by-line PR diff compliance against the linked `task-hub` mandatory specification and bilingual `docs/tasks/<TASK-UID>/README.md` handoff deliverable. |

### 7.2 Active Security & Architecture Audit Watchlist (`AUDIT-v2026.12.19-R3`)

| Finding ID | Severity | File:Line Anchor | Verified Forensic Evidence |
| :--- | :---: | :--- | :--- |
| `SEC-A3D-01` | **HIGH** | `schemas/category-registry.json:175-270; scripts/validators/` | **Schema-to-implementation plugin drift for 9 of 12 asset categories** — `schemas/category-registry.json` declares dedicated validator module paths (`scripts/validators/wearable.py`, `urban_prop.py`, `interior_decor.py`, `foliage_nature.py`, `tech_gadget.py`, `art_sculpture.py`, `modular_kit.py`, `animation_pack.py`, `environment_vfx.py`) that do not exist on disk; runtime silently routes them to `scripts/validators/generic.py`. |
| `SEC-A3D-02` | **HIGH** | `scripts/analyze_3d_model.py:340-356` | **KTX2 / Basis Universal texture validation blindness** — `inspect_textures()` whitelists `.ktx2`, `.exr`, and `.hdr` in `valid_exts`, but line 349 only decodes dimensions via Pillow for `.png/.jpg/.jpeg/.webp`. Consequently, `.ktx2` textures bypass resolution caps (`max_dim` stays `0` -> `N/A`) and 7-tier Basis Universal/UASTC/ETC1S header verification. |
| `SEC-A3D-03` | **HIGH** | `scripts/deploy_webhook.py:37,65,68; scripts/apply-branch-protection.sh:4-5` | **Unvalidated webhook URL scheme (`urllib.request.urlopen`) & legacy `iranpsc/Model3d-Metaverse-Rang` references** — `send_webhook()` passes `THREEDMETA_WEBHOOK_URL` directly to `urllib.request.urlopen()` without enforcing `https://` scheme or host allowlist (SSRF / `file://` scheme risk in misconfigured environments); `apply-branch-protection.sh:4-5` and `deploy_webhook.py:65` still default to legacy `iranpsc/Model3d-Metaverse-Rang`. |
| `SEC-A3D-04` | **MEDIUM** | `requirements.txt:1; .github/workflows/metarang-core.yml:16-36; scripts/generate_catalog.py` | **Zero automated pytest tests, unpinned `pillow>=10.0.0`, and CI `ai-spec-gate` missing `security-gate`** — Zero unit tests cover GLB binary parsing, Delta-E color tolerances, validator plugins, or webhook HMAC signatures; `generate_catalog.py` lacks `--help`/`argparse` guards (executing write side effects immediately on `--help`); `.github/workflows/metarang-core.yml` sets `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## 8. `task-hub` Issue-First Workflow, XP Attribution & 5 Governance Vaults

Every engineering or documentation change across the 40-repository **World of MetaRang** ecosystem follows a strict single-point-of-entry lifecycle governed by `WORLD-OF-METARANG/task-hub`. Direct pushes to `main` are forbidden. Contributors resolve an approved `Task-UID` under `task-hub`, attach the target repository sub-issue via GitHub's native Sub-Issues API before pushing any branch, sign every commit with DCO (`git commit -s`), document deliverables in bilingual `docs/tasks/<TASK-UID>/README.md`, and submit a Pull Request using the 4-section bilingual XP Ledger template. Upon squash-merge, `task-hub` automatically computes verified engineering XP, updates the contributor's international open-source resume, and broadcasts a signed 11-field receipt to the repository's Bale working group.

**Synchronized 5-Vault Governance Archive (`AUDIT-v2026.12.19-R3`):**
- **Vault 1 (`audit-engine`):** `catalog/3d-spatial-unity/assets-3d-models/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/assets-3d-models.symbols.json` (`35` symbols)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/assets-3d-models.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/3d-spatial-unity/assets-3d-models-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/assets-3d-models.md` (`Schema.org/SoftwareSourceCode`)

---

<!-- METARANG-GOV-GRAPH:START -->
## Live Governance, Cross-Repo Topology & Master Sheet Graph

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **Canonical Role & Layer:** `assets-3d-models` · `3d-unity` / `3d-spatial-unity` (`ci_profile: assets-3d-glb`) — Canonical GLB & 7-tier KTX2/BasisU 3D models, avatars & environment assets | مخزن رسمی مدل‌های سه‌بعدی GLB و بافت‌های ۷سطحی KTX2 متارنگ
- **GOV-STAGE-11 Delivery Route:** Direct governance-gated `PR -> main` (`dokploy_stage_enabled: false`)
- **Governance Control Plane:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Living Constitution `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Upstream Providers:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Downstream Consumers (`LOCKSTEP` Peers):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Cataloged Core Algorithms (`GOV-ALGO-10`):** [`ALG-GIS-04`](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/scripts/analyze_3d_model.py#L101-L117) (parse_texture_specs) · [Central Registry](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Live 10-Tab Master Google Sheet (Public Commenter Deep-Links):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
