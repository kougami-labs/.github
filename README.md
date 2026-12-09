<div align="left">

# KOUGAMI LABS

**Local-first browser utilities, deterministic file patchers, perceptual color workbenches, and editorial QA tools.**

Zero-install single-file HTML workbenches built to run offline on `file://` in Airplane Mode with 0 network requests, 0 bytes transferred post-load, zero accounts, and zero telemetry.

</div>

---

### Core Engineering Invariants

Every utility shipped out of Kougami Labs enforces five non-negotiable standards:

- **Airplane-Mode zero-network guarantee:** Zero external CDN fonts, analytics scripts, or phone-home beacons. Open DevTools Network tab in Airplane Mode on `file://` and verify `0 requests / 0 B transferred`.
- **Refined Unframed Mon identity system:** All tools share the Panel A integer-grid Caliper-Mon mark (`64x64` viewBox, `8.0u` light stroke and `-8.75%` `7.3u` dark-mode irradiation cut) with tool-specific modular cores and sub-240ms functional caliper motion.
- **Deterministic file safety:** File-mutating utilities pair anchored diffing with automatic timestamped `.bak` snapshots, non-destructive Undo stacks, and SHA-256 read-back verification.
- **Dual-ecosystem open-standard portability:** Canonical schemas (`W3C DTCG 2025.10 JSON`, `CommonMark`, `RFC 4180 UTF-8 CSV`, and foreignObject-free `inline SVG`) bridge mainstream suites (`Figma`, `LinkedIn`, `HubSpot`, `Notion`, `Substack`, `GitHub Docs`) and privacy/open-source ecosystems (`Penpot`, `Obsidian`, `Bluesky`, `Mastodon/Fediverse`, `Ghost`, `Substack`, `Nextcloud`, `Twenty`, `NocoDB`, `Baserow`, `Listmonk`, `Mautic`).
- **Zero-DRM clean-room open-core policy:** Physical two-artifact build split. Public Free Demos omit paid rule libraries and batch engines at build time (zero client-side feature flags, zero obfuscation theater, zero HWID/IP tracking). Self-contained Pro ZIP kits ship DRM-free with published SHA-256 checksums and a quiet top-bar Support and Sanitized LLM Diagnostic popover (0 bytes of user data).

---

### Active Release Queue

| Utility | Core Mark | Architecture & Portability | Status & Links |
| :--- | :--- | :--- | :--- |
| **Anti-Slop Output Linter (v1.2)** | Editorial Caret (Sunburst Pine) | Client-side 6-class structural AI-prose linter, rhythm sparkline, 25-step Undo, CommonMark / RFC 4180 CSV / JSON exports | **LIVE v1.2** · [Free Web Demo](https://kougami-labs.pages.dev/anti-slop-linter-demo.html) · [Pro Offline Kit ($9)](https://kougamilabs.gumroad.com/l/anti-slop-linter) |
| **Brand Forge (v3.1)** | Calibration Prism (Hanko Crimson) | OKLCH/sRGB gamut repair, interactive honeycomb harmony picker, WCAG 2.1 + APCA Lc, Machado CVD, 60/30/10 hex bar, OKLab logo pull, 20-pt SVG QA checker, W3C DTCG 2025.10 export | Packaging (Free Demo + Pro Kit) |
| **Long-Context File Patcher** | Splice Blocks (Signal Ochre) | Local File System Access API, anchored diff engine, `.bak` rollback, SHA-256 read-back, live token budgeter | Packaging (MIT Lite + Pro Kit) |
| **BYO-AI Social Production Studio** | Multi-Ratio Grid (Deep Slate) | Offline Canvas 2D / inline SVG / vector PDF engine consuming Brand Forge DTCG JSON, 3-tier safe zones, equal-spacing snapping, mainstream + Fediverse caption QA | In Build (Open-Core) |

**Published SHA-256 Checksum (Anti-Slop Linter Pro v1.2 ZIP):**
`Kougami_Labs_Anti_Slop_Linter_Pack_v1.2.zip`
`5e21db189b028075dc37009e81bdfc98ee00d0346e2b842eb071d21892aaefe2`
Verify locally in Airplane Mode on the [Kougami Labs Offline Verification Bench](https://kougami-labs.pages.dev/#bench).

---

### Standard Workbench Stack

- **Runtime:** Vanilla HTML5, CSS3, ES2023 JavaScript, HTML5 Canvas 2D, Inline SVG, Shadow DOM Web Components (`<kougami-mon>`)
- **Browser APIs:** File System Access API, Web Crypto (`crypto.subtle` SHA-256 with Pure-JS RFC 6234 `file://` fallback), OffscreenCanvas
- **Data Contracts:** W3C DTCG 2025.10 JSON, CommonMark (`.md`), RFC 4180 UTF-8 CSV, versioned JSON manifests
- **Distribution:** Public Cloudflare Pages demos (`https://kougami-labs.pages.dev`), MIT Lite repositories, and zero-DRM offline Pro ZIP kits

---

*Built for operators, technical writers, and independent teams who prefer tools they can inspect, verify, and run offline five years from now.*
