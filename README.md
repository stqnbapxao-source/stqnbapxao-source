<p align="center">
  <img src="./assets/structmint-og-banner.png" alt="StructMint — Deterministic Pay-Per-Event Apify Actors &amp; MCP Tools" width="100%" />
</p>

<h3 align="center">Deterministic Pay-Per-Event Apify Actors, Remote MCP Tools &amp; Open Automation Benchmarks</h3>

<p align="center">
  <a href="https://apify.com/structmint"><img src="https://img.shields.io/badge/Apify_Store-25_Actors_Live-10B981?style=flat-square" alt="Apify Store 25 Actors" /></a>
  <a href="https://marketplace.dify.ai/plugin/structmint/structmint_automation"><img src="https://img.shields.io/badge/Dify_Plugin-v0.3.0-2563EB?style=flat-square" alt="Dify Plugin v0.3.0" /></a>
  <a href="https://glama.ai/mcp/servers/stqnbapxao-source/structmint-b2b-automation-kit"><img src="https://img.shields.io/badge/Glama-Connector_100%25_%C2%B7_Server_92%25-059669?style=flat-square" alt="Glama Connector 100% / Server 92%" /></a>
  <a href="https://www.skillsdirectory.com/skills/stqnbapxao-source-structmint-pdf-ocr-tables"><img src="https://img.shields.io/badge/SkillsDirectory-Grade_A_100%2F100-10B981?style=flat-square" alt="SkillsDirectory Grade A 100/100" /></a>
  <a href="https://clawhub.ai/stqnbapxao-source/skills/structmint-automation"><img src="https://img.shields.io/badge/ClawHub-4_Skills-EA580C?style=flat-square" alt="ClawHub 4 Skills" /></a>
  <a href="https://hol.org/registry/plugins/io.github.stqnbapxao-source%2Fstructmint-media-pdf-mcp"><img src="https://img.shields.io/badge/HOL_Registry-Owner_Verified-111827?style=flat-square" alt="HOL Registry Owner Verified" /></a>
  <a href="https://huggingface.co/Structmint"><img src="https://img.shields.io/badge/Hugging_Face-Benchmarks-F59E0B?style=flat-square" alt="Hugging Face Benchmarks" /></a>
  <a href="https://www.kaggle.com/structmint"><img src="https://img.shields.io/badge/Kaggle-Datasets_%26_Notebooks-20BEFF?style=flat-square" alt="Kaggle Notebooks" /></a>
  <a href="https://stqnbapxao-source.github.io/structmint-blue-ocean-benchmarks/playground.html"><img src="https://img.shields.io/badge/Live_Playground-Try_Free_(No_Key)-7C3AED?style=flat-square" alt="Live Browser Playground" /></a>
</p>

StructMint builds stateless, container-free Pay-Per-Event utilities for **AI agents, n8n, Make, Dify, and TypeScript/Python pipelines** on [Apify](https://apify.com/structmint).

- **`$0` Failed-File Billing** — skipped, unchanged, silent, or failed items are never billed as outputs
- **Hard Spend Caps** — built-in `maxTotalChargeUsd` protection on every MCP tool and Actor run
- **`$5/mo` Free Apify Starter Credit** — every Apify account starts with `$5/mo` free usage (~2,000 OCR pages, ~1,400 CWV audits, ~900 min Whisper, or ~625 2x/4x upscales)

---

### Open-Source MIT CLI & GitHub Action Suite (`v0.1.0` — `$0` Local, CI Verified)

Run all 4 deterministic utilities 100% locally via `uvx` or GitHub Actions (`Python >=3.11`, zero telemetry), and escalate cleanly to our hosted Apify Actors or [Remote MCP (`v1.3.0`, 14 tools)](https://structmint-mcp.denkiz-aurora-web.workers.dev/mcp) (`$5/mo` free Apify starter credit with caller `APIFY_TOKEN`):

| MIT Repo (`v0.1.0`) | What It Runs Locally (`$0`, Verified) | Hosted Cloud & Remote MCP Counterparts |
|---|---|---|
| **[`pdf-table-diff`](https://github.com/stqnbapxao-source/pdf-table-diff)** ([`v0.1.0`](https://github.com/stqnbapxao-source/pdf-table-diff/releases/tag/v0.1.0)) | Borderless multi-page PDF invoice & schedule extraction/diff (`--key Line`), preserving leading zeros, wrapped descriptions, duplicate SKUs & page shifts (`40/40` tests) | [`pdf-structured-tables-watch`](https://apify.com/structmint/pdf-structured-tables-watch), [`pdf-image-ocr-text-extractor`](https://apify.com/structmint/pdf-image-ocr-text-extractor), [`contract-defined-terms-crossref-auditor`](https://apify.com/structmint/contract-defined-terms-crossref-auditor), [`drawing-reference-closure`](https://apify.com/structmint/drawing-reference-closure) |
| **[`csv-sku-guard`](https://github.com/stqnbapxao-source/csv-sku-guard)** ([`v0.1.0`](https://github.com/stqnbapxao-source/csv-sku-guard/releases/tag/v0.1.0)) | Zero-dep CSV/TSV/semicolon catalog & lead-list QA, keyed diff, offline URL checks & priority merge; guards `00105` & 16+ digit IDs (`33/33` tests) | [`dataset-lead-dedupe-normalizer`](https://apify.com/structmint/dataset-lead-dedupe-normalizer) (`.xlsx` `numFmtId="49"` & fuzzy match), [`bulk-file-media-downloader`](https://apify.com/structmint/bulk-file-media-downloader), [`google-sheets-dataset-sync`](https://apify.com/structmint/google-sheets-dataset-sync) |
| **[`font-fallback-audit`](https://github.com/stqnbapxao-source/font-fallback-audit)** ([`v0.1.0`](https://github.com/stqnbapxao-source/font-fallback-audit/releases/tag/v0.1.0)) | Offline `.ttf`/`.otf`/`.woff2` `cmap` & `@font-face` `unicode-range` diacritic fallback auditor (`vi`, `pl`, `tr`, `de`, `fr`, `es`, `cs`, `ro`) without headless Chrome (`29/29` tests) | [`localized-font-fallback-map`](https://apify.com/structmint/localized-font-fallback-map) (`$0` 3-locale demo, `$0.75/page-locale` live Chromium CDP + HarfBuzz repair verification) |
| **[`podcast-rag-chunker`](https://github.com/stqnbapxao-source/podcast-rag-chunker)** ([`v0.1.0`](https://github.com/stqnbapxao-source/podcast-rag-chunker/releases/tag/v0.1.0)) | Zero-dep offline Podcast RSS/Atom audio-URL preflight (`blob:`, HTML pages, SSRF) & speaker-turn-safe `.srt`/`.vtt`/`.json`/`.md` RAG chunker (`34/34` tests) | [`audio-podcast-transcriber`](https://apify.com/structmint/audio-podcast-transcriber) (Whisper INT8 `$0.0045–$0.0055/min` / BYOK `$0.0020–$0.0025/min`), [`rss-podcast-appstore-feed-json`](https://apify.com/structmint/rss-podcast-appstore-feed-json) |

---

### New: 5 Standalone Blue-Ocean Audit Tools ($0 Start Fee, 2 Free Built-in Demos Each)

Try the [Zero-Token Live Browser Playground](https://stqnbapxao-source.github.io/structmint-blue-ocean-benchmarks/playground.html) (no API key required) or inspect [Verified Benchmarks & JSON/n8n Examples](https://github.com/stqnbapxao-source/structmint-blue-ocean-benchmarks).

| Tool | What It Solves | Flat Pay-Per-Event Rate | Store |
|---|---|---|---|
| **Trade Show Booth Coverage & Route Team Allocator** | Obstacle-aware ExpoFP / vector floor-plan aisle routing across 1–8 reps (`9/10` live plans, `58.5%–83.3%` shorter walk paths) | `$25 / completed show plan` | [Open](https://apify.com/structmint/expo-floor-team-allocator) |
| **Construction Drawing Addendum & Detail Closure Checker** | Traces `detail/sheet` callouts across base bid PDFs + addenda (`100/100` labeled cases, `1.0` precision/recall) | `$25 / bid package (<= 100 sheets)` | [Open](https://apify.com/structmint/drawing-reference-closure) |
| **Contract & RFP Defined-Terms & Cross-Ref Auditor** | Section/schedule AST across PDF + DOCX exhibits for undefined/circular terms (`100/100` cases, `1.0` precision/recall) | `$20 / package (<= 150 pages)` | [Open](https://apify.com/structmint/contract-defined-terms-crossref-auditor) |
| **Localized Website Font Fallback & Subset Repair Map** | Chromium CDP + WOFF2 `cmap` & HarfBuzz diacritic fallback diagnostics + verified CSS repair patches (`100/100` cases) | `$0.75 / audited page-locale` | [Open](https://apify.com/structmint/localized-font-fallback-map) |
| **Apparel Size Chart Cross-Market Parity Reconciler** | Exact `Decimal` cm interval parity & garment/body separation with `$0` identical-chart dedup (`100/100` cases) | `$0.30 / unique chart pair` | [Open](https://apify.com/structmint/apparel-size-chart-parity) |

---

### Flagship Pay-Per-Event Actors

| Tool | Core Capability | Transparent Pay-Per-Event Rate | Store |
|---|---|---|---|
| **PDF & Image OCR Text Extractor** | Hybrid RapidOCR ONNX + digital PDF fast path (`99.23%` confidence, 4-angle EXIF/180° recovery) | `$0.0025 / OCR page` (`$0.0005` digital page) | [Open](https://apify.com/structmint/pdf-image-ocr-text-extractor) |
| **PDF Structured Tables & Watch** | Deterministic JSON/CSV/Markdown tables, page-cited RAG chunks & report diffs | `$0.004–$0.006 / PDF` (`$0` unchanged) | [Open](https://apify.com/structmint/pdf-structured-tables-watch) |
| **Audio & Podcast Whisper Transcriber** | Local Whisper INT8 + Silero VAD or BYOK Groq/OpenAI/Deepgram (`JSON`/`SRT`/`VTT`/RAG) | `$0.0045–$0.0055 / min` local (`$0.0020–$0.0025` BYOK) | [Open](https://apify.com/structmint/audio-podcast-transcriber) |
| **Bulk File & Media Downloader** | Parallel downloads, sharp WebP/AVIF conversion, SHA-256 skip, streaming `ARCHIVE.zip`, direct S3/R2/B2 sync | `$0.0014–$0.0018 / file` (`~$0.33 / 100 WebP→R2`) | [Open](https://apify.com/structmint/bulk-file-media-downloader) |
| **AI Image Upscaler (2x / 4x Batch)** | Pre-baked Real-ESRGAN ONNX upscaling with overlapping tiles & RGBA alpha transparency | `$0.008 / image` (`$0` failed images) | [Open](https://apify.com/structmint/ai-image-upscaler-2x-4x-batch) |
| **PageSpeed & Lighthouse CWV Auditor** | Bulk Lighthouse 12 + CrUX Core Web Vitals (`LCP`, `CLS`, `TBT`, `SEO`, `A11y`), Mobile/Desktop, CSV export | `$0.0035 / audit` (`$0` timeouts) | [Open](https://apify.com/structmint/pagespeed-lighthouse-cwv-auditor) |
| **Dataset Lead & List Dedupe Normalizer** | High-throughput CSV/Excel/Dataset deduplication, E.164/domain normalization & native `.csv`/`.xlsx` export | `$0.30 / 1k rows` (`$1.80 / 6k` clean rows) | [Open](https://apify.com/structmint/dataset-lead-dedupe-normalizer) |
| **Google Sheets Dataset Sync** | Bidirectional Apify ↔ Google Sheets export/upsert/import with Service Account JSON or Apps Script Webhook + 429 retry | `$0.005 / sync + $0.10 / 1k rows` (`$0` unchanged) | [Open](https://apify.com/structmint/google-sheets-dataset-sync) |

---

### Quick Connect & Open Ecosystem

- **4-Tool Open-Source MIT CLI & GitHub Action Suite (`v0.1.0`):** [`pdf-table-diff`](https://github.com/stqnbapxao-source/pdf-table-diff) (`40/40` tests) · [`csv-sku-guard`](https://github.com/stqnbapxao-source/csv-sku-guard) (`33/33` tests) · [`font-fallback-audit`](https://github.com/stqnbapxao-source/font-fallback-audit) (`29/29` tests) · [`podcast-rag-chunker`](https://github.com/stqnbapxao-source/podcast-rag-chunker) (`34/34` tests) — all `v0.1.0` releases CI & `uvx` verified, bridging cleanly to hosted Apify Actors & `https://structmint-mcp.denkiz-aurora-web.workers.dev/mcp`.
- **Interactive Zero-Token Browser Playground & Blue-Ocean Benchmarks:** [Launch Live Playground (`playground.html`)](https://stqnbapxao-source.github.io/structmint-blue-ocean-benchmarks/playground.html) · [`stqnbapxao-source/structmint-blue-ocean-benchmarks`](https://github.com/stqnbapxao-source/structmint-blue-ocean-benchmarks) · [Request a Free Public Verification Check](https://github.com/stqnbapxao-source/structmint-blue-ocean-benchmarks/issues/1)
- **1-Click Free-Tier Presets & Benchmark Samples:** [Try 1-Click Presets (`#apify-samples`)](https://stqnbapxao-source.github.io/structmint-b2b-automation-kit/#apify-samples) · [Submit a Public/Synthetic Sample (`#request-a-sample`)](https://stqnbapxao-source.github.io/structmint-b2b-automation-kit/#request-a-sample)
- **Self-Hosted n8n Community Node (`v0.1.1`, MIT, AI Agent Ready):** [`n8n-nodes-structmint`](https://github.com/stqnbapxao-source/n8n-nodes-structmint) · [Direct Tarball (`v0.1.1`) & 1080p Cloud Benchmark Video](https://github.com/stqnbapxao-source/n8n-nodes-structmint/releases/tag/v0.1.1)
- **Remote Streamable HTTP MCP (`v1.3.0`, 14 Tools, 0-Auth Discovery + Free CSV Preview):** `https://structmint-mcp.denkiz-aurora-web.workers.dev/mcp` (or OAuth at `https://mcp.apify.com`)
- **Pinned `npx` MCP / CLI:** `npx -y github:stqnbapxao-source/structmint-b2b-automation-kit#mcp-v1.2.0 --list`
- **MIT Hub, n8n/Make Templates & TypeScript SDK:** [`stqnbapxao-source/structmint-b2b-automation-kit`](https://github.com/stqnbapxao-source/structmint-b2b-automation-kit) · [Live Playground & Docs](https://stqnbapxao-source.github.io/structmint-b2b-automation-kit/)
- **Integrations:** [Official Dify Marketplace (`structmint_automation v0.3.0 (13 tools)`)](https://marketplace.dify.ai/plugin/structmint/structmint_automation) · [Glama MCP](https://glama.ai/mcp/servers/stqnbapxao-source/structmint-b2b-automation-kit) · [MCPRush (`v1.2.2`)](https://mcprush.com/stqnbapxao-source/structmint-automation-mcp) · [Agensi](https://www.agensi.io/skills/structmint-media-pdf-automation) · [ClawHub](https://clawhub.ai/stqnbapxao-source/skills/structmint-automation) · [agentskill.sh](https://agentskill.sh/@stqnbapxao-source)
- **Open Benchmarks & Engineering Notes:** [Hugging Face (`Structmint`)](https://huggingface.co/Structmint) · [Kaggle (`structmint`)](https://www.kaggle.com/structmint) · [Dev.to](https://dev.to/structmint) · [Hashnode](https://structmint.hashnode.dev) · [Daily.dev](https://daily.dev/structmint) · [Peerlist](https://peerlist.io/structmint) · [X (`@BapxaoStqn`)](https://x.com/BapxaoStqn)
