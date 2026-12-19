<div align="center">

  <!-- Responsive Auto-Switching Hero Banner -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="banner.svg?v=1">
    <source media="(prefers-color-scheme: light)" srcset="banner-light.svg?v=1">
    <img src="banner.svg?v=1" width="100%" alt="Matthew Betancourt — Implementation and Customer Success Specialist, Applied AI Workflows and Open-Source Author">
  </picture>

  <br><br>

  <!-- Swinging Lanyard ID Badge & Tech Stack Orbit -->
  <p align="center">
    <img src="lanyard.svg?v=1" width="40%" alt="Matthew Betancourt Digital ID Badge">
    <img src="stack.svg?v=2" width="59%" alt="Matthew Betancourt Tech Stack Orbit and Core Capabilities">
  </p>

</div>

---

### ⚡ About Me

> **Implementation & Customer Success Specialist | Applied AI Workflows & Systems | Open-Source Author & Contributor**
> 10+ years managing enterprise post-sales lifecycles, institutional client portfolios, and technical integrations across SaaS, fintech, and IoT.

At ButterflyMX (March 2025 – May 2026), I worked as an Implementation Project Specialist owning implementation lifecycle health, on-site activation, and CARR-to-Live-ARR billing gates across thousands of customer deployments. Alongside that core role, I volunteered as the team's Credal.ai power user, building Salesforce-backed agent workflows to automate billing audits and account triage. I am seeking Customer Success and Implementation roles where enterprise delivery intersects with applied AI.

Before ButterflyMX, I spent over a decade leading customer onboarding, executive relationship management, and revenue retention across tier-one financial data and trading platforms (**Refinitiv**, **Fitch Solutions**, **Enfusion**).

- 🤖 **Current Focus:** Deterministic document-to-Markdown pipelines (`pypdftomd`) and injection-safe enterprise CRM agent workflows
- 🏗️ **Enterprise Scale:** Governed **5,162 active implementations** and **8,214 live property records**; managed institutional books up to **$42M**
- 💬 **Ask Me About:** Post-sales implementation systems, RAG schema retrieval, Salesforce SOQL automation, and local-first PDF parsing

---

### 🚀 Featured Open-Source Engineering

| Repository | Focus & Capabilities | Tech Stack | Link |
| :--- | :--- | :--- | :---: |
| [**pypdftomd**](https://github.com/MattBetancourt/pypdftomd) | Local-first Python library, CLI & Agent Skill converting PDFs into layout-aware Markdown (**0.902** on 200-doc OpenDataLoader benchmark). | `Python` `PyMuPDF` `PyPI` `OCR` | [**Explore Repo →**](https://github.com/MattBetancourt/pypdftomd) |
| [**Credal Actions SDK**](https://github.com/Credal-ai/actions-sdk) | Enterprise TypeScript LLM tool connectors: Sheets metadata/fallback ([PR #534](https://github.com/Credal-ai/actions-sdk/pull/534)), SOQL-safe Salesforce activity pipeline ([PR #559](https://github.com/Credal-ai/actions-sdk/pull/559)), OOXML Google Docs comments ([PR #572](https://github.com/Credal-ai/actions-sdk/pull/572)). | `TypeScript` `SOQL` `Jest` `OOXML` | [**Explore Repo →**](https://github.com/Credal-ai/actions-sdk) |
| [**Open Code Review**](https://github.com/alibaba/open-code-review) | Consolidated GitHub API 422 batch review fallback handling in Alibaba's automated AI code review platform ([PR #661](https://github.com/alibaba/open-code-review/pull/661)). | `TypeScript` `GitHub API` `AI Review` | [**Explore Repo →**](https://github.com/alibaba/open-code-review) |
| [**DataPortals.org**](https://github.com/okfn/dataportals.org) | Global Socrata open-data catalog sweep adding 36 US portals & enriching 19 SODA API endpoints ([PR #455](https://github.com/okfn/dataportals.org/pull/455), [PR #418](https://github.com/okfn/dataportals.org/pull/418)). | `SODA API` `Frictionless` `Open Data` | [**Explore Repo →**](https://github.com/okfn/dataportals.org) |

<details>
<summary><strong>Deep Dive: Open-Source Contributions & Benchmarks</strong></summary>

#### [pypdftomd](https://github.com/MattBetancourt/pypdftomd) — Creator & Maintainer ([Latest Release](https://github.com/MattBetancourt/pypdftomd/releases/latest) · [PyPI](https://pypi.org/project/pypdftomd/) · [Benchmarks](https://github.com/MattBetancourt/pypdftomd-bench))
*Local-first Python library, CLI, and Agent Skill for converting PDFs into layout-aware Markdown for RAG ingestion and privacy-sensitive document pipelines.*

- **Deterministic Layout Reconstruction:** Reconstructs multi-column reading order, headings, lists, tables, and native HTTP(S) links directly from PyMuPDF geometry with repeating running header/footer suppression — zero external APIs, GPUs, or neural layout models.
- **Reproducible Benchmark Quality:** Scores **0.902 overall** on the full 200-document OpenDataLoader benchmark ([`pypdftomd-bench`](https://github.com/MattBetancourt/pypdftomd-bench)), leading evaluated peers on text sequence fidelity (**NID 0.926 / NID-S 0.928**) and heading grouping (**MHS 0.850 / MHS-S 0.913**), with documented table-structure trade-offs against ML table models.
- **Production Packaging & Operations:** Minimal two-dependency base install (`PyMuPDF` + `Pillow`), published on [PyPI](https://pypi.org/project/pypdftomd/) via OIDC Trusted Publishing (`pip install pypdftomd` / `uvx pypdftomd`) with a companion `gh skill` Agent Skill; supports raster and dense vector figure export (`--images-output`), structured table export (`--tables-output`), optional local OCR (direct Tesseract subprocess / RapidOCR), explicit failure and `unaligned_table` signaling (`<!-- extraction-warning: ... -->`), and opt-in caching; verified on Ubuntu and Windows CI (`AGPL-3.0-or-later`).

#### [Credal Actions SDK](https://github.com/Credal-ai/actions-sdk) — Contributor
*Enterprise TypeScript framework for LLM tool calling, secure data connectors, and agentic workflows.*

- **`getSpreadsheetMetadata` ([PR #534](https://github.com/Credal-ai/actions-sdk/pull/534) — Merged):** Designed metadata extraction using field masks to minimize memory footprints and reduce API token overhead; built a fallback-driven XLSX download pipeline to bypass native Google Sheets API timeout limits on large workbooks.
- **`salesforce/getCleanActivityRecords` ([PR #559](https://github.com/Credal-ai/actions-sdk/pull/559) — Open PR):** Built an end-to-end data normalization and security pipeline for AI agents to ingest Salesforce email communication histories with lexical SOQL injection guards, regex-based HTML/quote-chain stripping, deterministic thread deduplication, and a **55 Jest unit test suite**.
- **`readCommentsOnDoc` ([PR #572](https://github.com/Credal-ai/actions-sdk/pull/572) — Open PR):** Built Google Docs comment and anchor text extraction with deterministic `O(n)` merging of Google Drive API metadata and raw OpenXML (OOXML) structures plus zip-bomb decompression stream guards ([working fork](https://github.com/MattBetancourt/credal-doc-and-comments/blob/main/src/actions/providers/google-oauth/readCommentsOnDoc.ts)).

#### [Open Code Review (Alibaba)](https://github.com/alibaba/open-code-review) — Contributor
- **Batch 422 Fallback Handling ([PR #661](https://github.com/alibaba/open-code-review/pull/661) — Merged):** Fixed GitHub API 422 review fallback handling so surviving comments are grouped into a single consolidated fallback review instead of posting N separate comments.

#### [DataPortals.org](https://github.com/okfn/dataportals.org) — Contributor
- **Socrata Catalog Sweep ([PR #455](https://github.com/okfn/dataportals.org/pull/455) — Merged):** Audited and verified Socrata open-data entries across the global catalog — added 36 live US state, county, and city portals, enriched 19 existing rows with verified SODA API endpoints (2 → 61), repointed 7 dead URLs, and corrected 13 platform migrations (`frictionless validate` passing).
- **NYC & Boston Portal Fixes ([PR #418](https://github.com/okfn/dataportals.org/pull/418) — Merged):** Restored stale municipal endpoints and platform metadata for New York City and Boston open data portals.

</details>

---

### 🏢 Enterprise Customer Success & Operations Track Record

- **ButterflyMX (PropTech & IoT Access Control, Implementation Project Specialist, March 2025 – May 2026):** Governed implementation lifecycle health, on-site activation milestones, and CARR-to-Live-ARR billing gates across an active pipeline of **5,162 customer implementations** and **8,214 live property records**. Maintained a 35+ daily intervention cadence across contractors and property managers.
- **Refinitiv / Thomson Reuters (Risk Intelligence & Compliance):** Managed a **$4.8M ARR ($400K MRR)** institutional portfolio across 30+ enterprise accounts and 2,000+ end users (World-Check KYC/AML, Sanctions, PEP screening), driving adoption and renewal outcomes through proactive usage-based risk analysis, QBRs, and high-compliance U.S. government agency workflows.
- **Fitch Solutions (Credit Ratings & Macro Intelligence):** Customer Success Manager, Global Accounts supporting a **$42M institutional book of business** across tier-one banks and financial institutions, leading onboarding, usage-monitored outreach, and renewal strategy for fixed-income intelligence feeds.
- **Enfusion (Fintech / Investment Operations):** Provided technical and integration support for **15+ hedge funds and asset managers** on a cloud-native investment management platform, covering onboarding support, reconciliation-break triage, and third-party connectivity coordination.

---

### 🧠 Applied AI Systems (ButterflyMX)

#### 1. Two-Tier Semantic Translation Layer with Delegated Execution
Architected a multi-agent retrieval and intelligence engine separating nondeterministic business reasoning from deterministic, injection-safe execution:
- **Orchestration Tier:** Evaluates natural language business requests, handles user disambiguation, maps operational vocabulary to API field taxonomies, and enforces human-in-the-loop write approval gates.
- **Delegated Execution Tier:** Strictly read-only sub-agent compiling mapped requests into validated, injection-safe SOQL queries executed against live Salesforce REST APIs.
- Automated account triage, billing audits, and lifecycle risk across **5,162 active customer implementations** and **8,214 live property records**, letting operations run account health audits directly without waiting on engineering sprint cycles.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/two-tier-architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/two-tier-architecture-light.svg">
  <img alt="Two-Tier Semantic Translation Layer with Delegated Execution architecture diagram" src="./assets/two-tier-architecture-light.svg">
</picture>

#### 2. Empirical RAG Auditing & Metadata-Gated Retrieval
- Diagnosed an out-of-the-box **96% semantic search failure/warning rate** when using standard dense vector similarity on programmatic API field names and schemas.
- Replaced naive vector RAG with a structured, metadata-gated **Smart Filtering v3** retrieval architecture enforcing strict similarity scoring thresholds, validated against a mined production corpus of **17,086 SOQL queries** across **96 Salesforce objects** and **1,534 fields**.
- Eliminated schema-lookup failures during customer account reviews.

#### 3. Two-Pass Context Optimization (94% Payload Compression)
- Solved silent context-window truncation and data loss caused by unstructured email reply chains (5–20 KB per record in CRM activity logs).
- Designed a **Two-Pass Task Triage Algorithm**: Pass 1 scans lightweight subject lines and risk trigger words (`cancel`, `permit`, `TCO`, `refund`, `go-live`); Pass 2 selectively pulls deep conversational history only for high-signal records while filtering out internal notes.
- Compressed per-project activity payloads by **94% (~165 KB down to ~10 KB)** prior to model ingestion, preserving communication history across multi-year accounts and surfacing churn and go-live signals in seconds.

#### 4. Relational CRM Entity Modeling
- Uncovered and resolved a **95% data omission rate** in customer reference discovery caused by continuous building management turnover and overlapping CRM account hierarchies.
- Developed multi-source relational traversal logic across operating accounts, physical building entities, and corporate parent hierarchies, preventing customer misattribution and preserving continuous account ownership during management transitions.

> **Note on private work:** Property-intelligence tooling (municipal permits, ownership, violations, and TCO research via Socrata SODA and ArcGIS REST APIs) lives in a private repository; sanitized architectures and case studies are available on request.

---

### 🐍 Contribution Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MattBetancourt/MattBetancourt/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/MattBetancourt/MattBetancourt/output/github-contribution-grid-snake.svg">
    <img src="https://raw.githubusercontent.com/MattBetancourt/MattBetancourt/output/github-contribution-grid-snake.svg" alt="GitHub Contribution Snake Animation" width="100%">
  </picture>
</div>

---

### 📫 Connect & Collaborate

<p align="center">
  Open to Customer Success, Implementation, and Solutions roles where enterprise delivery intersects with applied AI.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/matthew-betancourt-csm/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  &nbsp;&nbsp;
  <a href="mailto:me@mattbetancourt.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  &nbsp;&nbsp;
  <a href="https://pypi.org/project/pypdftomd/"><img src="https://img.shields.io/badge/PyPI-pypdftomd-3775A9?style=for-the-badge&logo=pypi&logoColor=white" alt="pypdftomd on PyPI" /></a>
  &nbsp;&nbsp;
  <a href="https://github.com/MattBetancourt"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>
