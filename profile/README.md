<div align="left">

# Kougami Labs

**Local-first browser utilities, deterministic file patchers, and design-system workbenches.**

Zero-install single-file HTML tools that run completely offline in your browser — no backend servers, no account walls, and no telemetry.

</div>

---

### Core Engineering Principles

Every utility shipped out of Kougami Labs follows the same four local-first invariants:

- **Single-file portability:** Runs directly from disk or static hosting with zero build steps, zero runtime dependencies, and zero SaaS lock-in.
- **Deterministic safety:** File-mutating tools pair structured diffing with automatic timestamped `.bak` snapshots and Web Crypto SHA-256 read-back verification before declaring a write complete.
- **Perceptual accuracy:** Visual and layout workbenches use audited sRGB/OKLCH gamut math, WCAG 2.1 + APCA contrast checks, and exact export geometry rather than guesswork defaults.
- **Zero telemetry by design:** Your files, brand tokens, and drafts stay on your machine. Nothing is uploaded, tracked, or fingerprinted.

---

### Active Release Queue

| Utility | Category | Architecture | Release Track |
| :--- | :--- | :--- | :--- |
| **Long-Context File Patcher** | Document & Vault Ops | Local File System Access API, anchored diff engine, `.bak` rollback, SHA-256 read-back, live token budgeter | Packaging (MIT Lite + Pro Kit) |
| **Brand Forge** | Design Systems & Color | Perceptual OKLCH/sRGB gamut repair, WCAG + APCA Lc audit, CVD simulation, 60/30/10 hex bar, W3C DTCG 2025.10 JSON export | Packaging (Free Web Demo + Pro Kit) |
| **BYO-AI Social Production Studio** | Visual Publishing & QA | Offline Canvas 2D / SVG / Vector PDF engine consuming Brand Forge JSON tokens, safe-zone templates, and caption QA linter | In Development (Open-Core) |
| **Anti-Slop Output Linter** | Editorial & LLM QA | Client-side structural linter catching repetitive AI phrasing patterns, cadence tells, and formatting drift | Packaging (Offline HTML Utility) |

---

### Standard Workbench Stack

- **Runtime:** Vanilla HTML5, CSS3, ES2023 JavaScript, HTML5 Canvas 2D, Inline SVG
- **Browser APIs:** File System Access API, Web Crypto (`crypto.subtle` SHA-256), OffscreenCanvas
- **Data Contracts:** Standardized JSON envelopes (`schemaVersion`, portable token bundles, W3C DTCG 2025.10)
- **Distribution:** Open-source MIT Lite utilities on GitHub + static Cloudflare Pages demos + self-contained offline Pro kits

---

*Built for operators, technical writers, and independent teams who prefer tools they can inspect, audit, and run offline five years from now.*
