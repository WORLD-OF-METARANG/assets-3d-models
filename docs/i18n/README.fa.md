<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:34:06Z | 4346139ca0da -->
<div dir="rtl" lang="fa-IR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / assets-3d-models" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/assets-3d-models" />
  <meta itemprop="programmingLanguage" content="Python 3.12 (Pillow, Tkinter), glTF 2.0 / GLB, JSON Schema, HMAC-SHA256 Webhook, Git LFS" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="fa-IR" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**زبان‌های رسمی (۷/۷):** [English](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/docs/i18n/README.ja.md)
> **Governance Role (`3d-spatial-unity` · `REPO-030`):** کارخانه رسمی گیت‌آپس دارایی‌های سه‌بعدی و موتور اعتبارسنجی خودکار **`MR-3D-EXEC-V5.0`** برای **متاورس رنگ (متارنگ)** و جزیره آریانا (`41` فایل ردیابی‌شده، `9` ماژول پایتون با `1,432` خط کد، `35` نماد نمایه‌شده و `12` فرم ایشوی تخصصی). شامل ممیزی باینری GLB/glTF 2.0 (بودجه پالیگان، ابعاد متریک، اسکلت Ready Player Me و ۱۰ زیرنوع خودروی Unity 6)، انطباق رنگ CIELAB `Delta-E`، ردیابی Git LFS (تا ۱۰۰ مگابایت)، ابزار گرافیکی آفلاین Tkinter، تولید کاتالوگ و ارسال وب‌هوک امضاشده با `HMAC-SHA256` (`X-MetaRang-Signature-256`) به `WORLD-OF-METARANG/shop-3d-api`.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / assets-3d-models` (کارخانه گیت‌آپس و موتور اعتبارسنجی ۱۲ دسته‌بندی مدل‌های سه‌بعدی `MR-3D-EXEC-V5.0`)

کارخانه رسمی گیت‌آپس دارایی‌های سه‌بعدی و موتور اعتبارسنجی خودکار **`MR-3D-EXEC-V5.0`** برای **متاورس رنگ (متارنگ)** و جزیره آریانا (`41` فایل ردیابی‌شده، `9` ماژول پایتون با `1,432` خط کد، `35` نماد نمایه‌شده و `12` فرم ایشوی تخصصی). شامل ممیزی باینری GLB/glTF 2.0 (بودجه پالیگان، ابعاد متریک، اسکلت Ready Player Me و ۱۰ زیرنوع خودروی Unity 6)، انطباق رنگ CIELAB `Delta-E`، ردیابی Git LFS (تا ۱۰۰ مگابایت)، ابزار گرافیکی آفلاین Tkinter، تولید کاتالوگ و ارسال وب‌هوک امضاشده با `HMAC-SHA256` (`X-MetaRang-Signature-256`) به `WORLD-OF-METARANG/shop-3d-api`.

> **اعلان امنیتی و مخزن عمومی: هرگز اطلاعات محرمانه محیط تولید، کلیدهای امضای JWT/RSA، کلیدهای خصوصی TLS، مقادیر `.env` یا توکن‌های رمزنگاری‌نشده را در شاخه‌ها، ایشوها یا Pull Requestهای عمومی ثبت نکنید. آسیب‌پذیری‌های امنیتی را صرفاً به‌صورت محرمانه مطابق `SECURITY.md` گزارش دهید.**

---

## ۱. نقش معماری و طبقه‌بندی حاکمیتی چهاربعدی (4D Taxonomy)

کارخانه رسمی گیت‌آپس دارایی‌های سه‌بعدی و موتور اعتبارسنجی خودکار **`MR-3D-EXEC-V5.0`** برای **متاورس رنگ (متارنگ)** و جزیره آریانا (`41` فایل ردیابی‌شده، `9` ماژول پایتون با `1,432` خط کد، `35` نماد نمایه‌شده و `12` فرم ایشوی تخصصی). شامل ممیزی باینری GLB/glTF 2.0 (بودجه پالیگان، ابعاد متریک، اسکلت Ready Player Me و ۱۰ زیرنوع خودروی Unity 6)، انطباق رنگ CIELAB `Delta-E`، ردیابی Git LFS (تا ۱۰۰ مگابایت)، ابزار گرافیکی آفلاین Tkinter، تولید کاتالوگ و ارسال وب‌هوک امضاشده با `HMAC-SHA256` (`X-MetaRang-Signature-256`) به `WORLD-OF-METARANG/shop-3d-api`.

| بُعد حاکمیتی | مقدار راستی‌آزمایی‌شده از کد منبع | مرجع رسمی |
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

## ۲. معماری میان‌مخزنی و توپولوژی اجرایی

### ۲.۱ نمودار جریان وابستگی‌ها و شعاع اثر میان‌مخزنی

```mermaid
flowchart LR
    ART["3D Artist / Blender / Substance"] -->|"PR + Git LFS (<=100MB .glb/.ktx2)"| REPO["assets-3d-models (MR-3D-EXEC-V5.0)"]
    REPO -->|"ci-actions@v2 gate-3d-v5-analysis"| ANA["scripts/analyze_3d_model.py + validators/*"]
    ANA -->|"schemas/category-registry.json"| REG["12-Category Plugin Registry"]
    REPO -->|"HMAC-SHA256 X-MetaRang-Signature-256"| SHOP["shop-3d-api (3DMeta-Shop Marketplace)"]
    SHOP -->|"Published Catalog & Licenses"| WEB["shop-3d-web"]
    REPO -->|"Unity 6 Prefabs & GLB/KTX2"| CLI["world-3d-client (Unity 6000.2.6f2)"]
```

### ۲.۲ نمودار توالی زمان اجرا و تعامل پروتکل‌های فضایی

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

## ۳. کالبدشکافی ساختار کد و ماتریس کامل نمادهای عمومی (AST)

### ۳.۱ ساختار دایرکتوری‌های راستی‌آزمایی‌شده مخزن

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

### ۳.۲ سطح نمادها و سرویس‌های استخراج‌شده از کد منبع

Full `35`-symbol snapshot is archived in `WORLD-OF-METARANG/code-graph/snapshots/repos/assets-3d-models.symbols.json`:

| نماد / سرویس | نوع | مسیر فایل و خط |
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

## ۴. ماتریس راستی‌آزمایی قراردادها، پروتکل‌ها و اتصالات میان‌مخزنی

### ۴.۱ وضعیت انطباق قراردادهای Protobuf، وب‌هوک و دارایی‌های سه‌بعدی

| مخزن همتا / قرارداد | پروتکل / رابط | وضعیت راستی‌آزمایی ممیزی |
| :--- | :--- | :--- |
| `shop-3d-api` | `deploy_webhook.py` (`X-MetaRang-Signature-256`, `X-MetaRang-Idempotency-Key`, `schema 5.0.0`) | VERIFIED (HTTPS allowlist hardening queued in `MR-A3D-02`) |
| `world-3d-client` | Unity 6 vehicle node names (`Wheel_FL..RR`, `SteeringWheel`, `Rotor_Main`) & RPM avatar bones | VERIFIED (KTX2 binary header check queued in `MR-A3D-01`) |
| `schemas/category-registry.json` | 12-Category validator plugin mapping | DRIFT (`SEC-A3D-01`: 9 categories reference uncreated modules routed to `generic.py`) |
| `ci-actions@v2` | `domain-pr-gates / gate-3d-v5-analysis` | VERIFIED (`analyze_3d_model.py` + `requirements.txt` Pillow `>=10.0.0`) |

### ۴.۲ نمونه کد رسمی اتصال و بهره‌برداری پروتکلی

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

## ۵. دستورات دقیق نصب، همگام‌سازی، بیلد و اعتبارسنجی محلی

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

## ۶. ماتریس پیکربندی محیط، اهداف بیلد و متغیرهای زمان اجرا

| کلید پیکربندی / هدف بیلد | لایه اجرایی | نقش عملیاتی و مرز امنیتی |
| :--- | :--- | :--- |
| `THREEDMETA_WEBHOOK_URL` | Deploy Webhook | HTTPS endpoint in `shop-3d-api` receiving `model.published` JSON payloads (must enforce `https://`). |
| `THREEDMETA_WEBHOOK_SECRET` | HMAC-SHA256 Signing | Shared secret generating `X-MetaRang-Signature-256: sha256=<hex>` header. |
| `GITHUB_TOKEN` | Issue Spec Fetch | Optional Bearer token for `fetch_github_issue()` API calls in `analyze_3d_model.py`. |
| `GITHUB_REPOSITORY` | Webhook Payload | Repository slug (`WORLD-OF-METARANG/assets-3d-models`; default still legacy `iranpsc/...` per `SEC-A3D-03`). |
| `Git LFS (.gitattributes)` | Binary Storage | Tracks `.glb/.gltf/.bin/.fbx/.blend/.ktx2/.png/.jpg/.jpeg/.webp/.exr/.hdr` (`<=100MB` max package). |

---

## ۷. حاکمیت ۴ دروازه‌ای Zero-Override (`ci-actions@v2`) و فهرست یافته‌های ممیزی

### ۷.۱ چهار دروازه سخت‌گیرانه و تغییرناپذیر کیفیت و امنیت

| دروازه اجباری | ورک‌فلو قابل استفاده مجدد (`ci-actions@v2`) | دامنه اعمال قطعی |
| :--- | :--- | :--- |
| دروازه ۱: `governance` | `reusable-pr-governance.yml@v2` | اعتبارسنجی عنوان Conventional Commit، امضای حقوقی `Signed-off-by` (DCO)، شناسه شهروندی (`HM-\d{4,10}`)، `Task-UID` و اتصال قطعی به زیر‌ایشوی مخزن. |
| دروازه ۲: `auto-ci` و `domain-pr-gates` | `reusable-auto-ci.yml@v2` و `reusable-domain-pr-gates.yml@v2` | تشخیص خودکار پشته فناوری، اعتبارسنجی JSON/YAML/اسکیما، اجرای سوئیت تست‌های واحد/خودآزمون، دروازه تحلیل سه‌بعدی v5 (`gate-3d-v5-analysis`) و اجبار پایان خط LF. |
| دروازه ۳: `security-gate` | `reusable-security-gate.yml@v2` | اسکن نشت اسرار با Gitleaks، تحلیل ایستا با Semgrep SAST، ممیزی آسیب‌پذیری وابستگی‌ها با Trivy، پین ۴۰ کاراکتری SHA اکشن‌ها و تیم قرمز هوش مصنوعی تحت سیاست Zero-Override. |
| دروازه ۴: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | ممیزی خط‌به‌خط تغییرات PR در برابر الزامات قطعی ایشوی `task-hub` و سند تحویل دوزبانه در مسیر `docs/tasks/<TASK-UID>/README.md`. |

### ۷.۲ یافته‌های فعال ممیزی امنیتی و معماری (`AUDIT-v2026.12.19-R3`)

| شناسه یافته | شدت | نشانی فایل و خط | شواهد قطعی کالبدشکافی |
| :--- | :---: | :--- | :--- |
| `SEC-A3D-01` | **HIGH** | `schemas/category-registry.json:175-270; scripts/validators/` | **Schema-to-implementation plugin drift for 9 of 12 asset categories** — `schemas/category-registry.json` declares dedicated validator module paths (`scripts/validators/wearable.py`, `urban_prop.py`, `interior_decor.py`, `foliage_nature.py`, `tech_gadget.py`, `art_sculpture.py`, `modular_kit.py`, `animation_pack.py`, `environment_vfx.py`) that do not exist on disk; runtime silently routes them to `scripts/validators/generic.py`. |
| `SEC-A3D-02` | **HIGH** | `scripts/analyze_3d_model.py:340-356` | **KTX2 / Basis Universal texture validation blindness** — `inspect_textures()` whitelists `.ktx2`, `.exr`, and `.hdr` in `valid_exts`, but line 349 only decodes dimensions via Pillow for `.png/.jpg/.jpeg/.webp`. Consequently, `.ktx2` textures bypass resolution caps (`max_dim` stays `0` -> `N/A`) and 7-tier Basis Universal/UASTC/ETC1S header verification. |
| `SEC-A3D-03` | **HIGH** | `scripts/deploy_webhook.py:37,65,68; scripts/apply-branch-protection.sh:4-5` | **Unvalidated webhook URL scheme (`urllib.request.urlopen`) & legacy `iranpsc/Model3d-Metaverse-Rang` references** — `send_webhook()` passes `THREEDMETA_WEBHOOK_URL` directly to `urllib.request.urlopen()` without enforcing `https://` scheme or host allowlist (SSRF / `file://` scheme risk in misconfigured environments); `apply-branch-protection.sh:4-5` and `deploy_webhook.py:65` still default to legacy `iranpsc/Model3d-Metaverse-Rang`. |
| `SEC-A3D-04` | **MEDIUM** | `requirements.txt:1; .github/workflows/metarang-core.yml:16-36; scripts/generate_catalog.py` | **Zero automated pytest tests, unpinned `pillow>=10.0.0`, and CI `ai-spec-gate` missing `security-gate`** — Zero unit tests cover GLB binary parsing, Delta-E color tolerances, validator plugins, or webhook HMAC signatures; `generate_catalog.py` lacks `--help`/`argparse` guards (executing write side effects immediately on `--help`); `.github/workflows/metarang-core.yml` sets `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## ۸. چرخه کار Issue-First در `task-hub`، ثبت امتیاز XP و ۵ خزانه حاکمیتی

تمامی تغییرات مهندسی و مستندسازی در منظومه ۴۰ مخزنی **متاورس رنگ (متارنگ)** از یک چرخه واحد Issue-First تحت فرماندهی `WORLD-OF-METARANG/task-hub` پیروی می‌کنند. ارسال مستقیم به شاخه `main` ممنوع است. مشارکت‌کنندگان ابتدا شناسه مصوب `Task-UID` را از `task-hub` دریافت کرده، پیش از پوش شاخه، زیر‌ایشوی مخزن مقصد را از طریق Sub-Issues API به ایشوی والد متصل می‌کنند، تمام کامیت‌ها را با امضای DCO (`git commit -s`) ثبت کرده، خروجی را در سند دوزبانه `docs/tasks/<TASK-UID>/README.md` مستند می‌سازند و Pull Request را با قالب ۴ بخشی XP Ledger ارسال می‌کنند. پس از ادغام، سامانه امتیاز XP تاییدشده را محاسبه کرده، رزومه بین‌المللی متن‌باز متخصص را به‌روزرسانی می‌کند و رسید امضاشده ۱۱ فیلدی را به گروه بله مخزن مخابره می‌نماید.

**بایگانی همگام‌سازی‌شده در ۵ خزانه حاکمیتی (`AUDIT-v2026.12.19-R3`):**
- **Vault 1 (`audit-engine`):** `catalog/3d-spatial-unity/assets-3d-models/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/assets-3d-models.symbols.json` (`35` symbols)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/assets-3d-models.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/3d-spatial-unity/assets-3d-models-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/assets-3d-models.md` (`Schema.org/SoftwareSourceCode`)

---

<!-- METARANG-GOV-GRAPH:START -->
## گراف زندهٔ حاکمیت، توپولوژی میان‌مخزنی و گوگل‌شیت مرکزی

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **نقش رسمی و لایهٔ معماری:** `assets-3d-models` · `3d-unity` / `3d-spatial-unity` (`ci_profile: assets-3d-glb`) — Canonical GLB & 7-tier KTX2/BasisU 3D models, avatars & environment assets | مخزن رسمی مدل‌های سه‌بعدی GLB و بافت‌های ۷سطحی KTX2 متارنگ
- **مسیر تحویل GOV-STAGE-11:** مسیر استاندارد `PR -> main` با گیت‌های حاکمیتی (`dokploy_stage_enabled: false`)
- **مخزن‌های صفحهٔ کنترل حاکمیت:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [قانون اساسی زنده `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **تأمین‌کنندگان بالادستی:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **مصرف‌کنندگان پایین‌دستی (همتایان `LOCKSTEP`):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **الگوریتم‌های ثبت‌شدهٔ هسته (`GOV-ALGO-10`):** [`ALG-GIS-04`](https://github.com/WORLD-OF-METARANG/assets-3d-models/blob/main/scripts/analyze_3d_model.py#L101-L117) (parse_texture_specs) · [رجیستری مرکزی](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **گوگل‌شیت مرکزی ۱۰ تبه (لینک‌های مستقیم عمومی با سطح Commenter):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
