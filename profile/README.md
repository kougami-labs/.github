<p align="left">
  <a href="https://kougamilabs.com/">
    <img src="https://kougamilabs.com/og/og-hub.png?v=4" alt="Kougami Labs — Privacy-first. Always offline." width="760" />
  </a>
</p>

# Kougami Labs

**Privacy-first, offline-capable browser tools you buy once and keep.**

Zero accounts. Zero cloud file uploads. Zero background tracking.

[Website](https://kougamilabs.com/) · [Open Kougami Folio Free](https://kougamilabs.com/folio/) · [Release Feed](https://kougamilabs.com/releases.json) · [X (@KougamiLabs)](https://x.com/KougamiLabs) · [LinkedIn](https://www.linkedin.com/company/kougami-labs/) · [Support](mailto:support@kougamilabs.com)

---

## Flagship #01 · Kougami Folio (v1.2.3)

Offline-first browser studio for multi-size social graphics, 4:5 LinkedIn PDF carousels, 300 DPI printable PDFs, and local CSV-to-ZIP batch card rendering.

| Tier | Pricing | What You Get |
| :--- | :--- | :--- |
| **Kougami Folio Free** | **$0 forever** | Full browser studio at [kougamilabs.com/folio](https://kougamilabs.com/folio/), zero login, zero cloud uploads, watermark-free PNG & pure SVG exports, 8 languages |
| **Kougami Folio Pro** | **$49 one-time** *(country-adjusted pricing across 217 countries)* | 2 devices, unlimited local CSV/JSON-to-ZIP batching, 300 DPI multi-page PDF, per-effect colors, 9-slice frames, custom local fonts, instant hosted updates + standalone offline ZIP backup |
| **Kougami Folio Studio** | **$79 one-time** *(flat USD, auto local-currency FX)* | 4 devices, everything in Pro + 6 industry template packs, zero-login HTML Client Approval Proof Deck, bulk social scheduler CSV export + standalone offline ZIP backup |

**Honest scope:** Static graphics, carousels, and batch cards only. No video editing, no stock photo library, no 3D PSD mockups, no CMYK offset prepress, and no multiplayer cloud editing.

---

## Recent Releases

### v1.2.3 (2026-12-13) — Instant Hosted Auto-Updates & One-Click License Sync
- Upgraded the offline PWA Service Worker to network-first with automatic per-release cache invalidation so online users receive new builds on Visit 1 while retaining full offline fallback.
- Added an instant Reload Now notification toast whenever an activated Pro or Studio session downloads a newer offline bundle in the background.
- Added a 1-click Sync Latest Update button inside the License Activation dialog so buyers can pull the latest version on demand.

### v1.2.2 (2026-12-13) — Per-Effect Color Pickers, Mobile Studio Overhaul, Manual Update Check & Plain-Language 8-Locale Polish
- Added per-effect color selectors (brand token or custom hex) for vignette, borders, procedural frames, gradients, and elevation across Canvas 2D and SVG exports.
- Rebuilt mobile studio ergonomics with a 3-state canvas height toggle (Compact / Fit / Expand), long-press touch tooltips, scrollable full-height mobile Settings, and tighter horizontal swipe showcase cards.
- Added a strictly manual opt-in Check for Updates button (zero background requests on cold load) with plain-English Terms & Privacy disclosures.
- Restored the Parent Lab Caliper-Mon mark and daylight social share card on kougamilabs.com, scrubbed pricing/tech jargon across all 8 locales with natural Taglish, aligned the lab strip, and added X & LinkedIn links.

### v1.2.1 (2026-12-12) — Kougami Folio Flagship Hub, Local ZIP Compression & Rich Social Previews
- Redesigned kougamilabs.com around Kougami Folio Free with instant specimen deep-links and transparent Dodo checkout pricing (country-adjusted Pro pricing across 217 countries; Studio flat USD with 4 devices + 6 packs).
- Upgraded Pro & Studio offline backup downloads to DEFLATE level-9 local ZIP archives (~73% smaller) with published SHA-256 checksums.
- Shipped 12 static PWA/favicon icons and 1200x630 OpenGraph preview cards across all routes.

### v1.1.0 (2026-12-09) — Kougami Folio v1.1 · Focused Blossom, Floating Canvas Quick-Bar, Curated Remix, Pro DLC & 6-Market i18n
- Restored distinct Parent Compass Diamond favicon on Hub & Terms while keeping Multi-Ratio Grid favicon on Folio.
- Redesigned Hub with Visual Output Proof Showcase above the bench, PB_01 Pricing Band ($0 / $49 / $79), and expandable Wave 2 Spec Drawers.
- Promoted Section Rule Line, Page Counter, Ratio Stamp, and Media Frame to interactive layers with a Contextual Floating Canvas Quick-Bar.
- Eliminated native select dropdowns in style pickers (inline visual pills + floating visual popover trays) and added resizable scrollable inspector cards.
- Upgraded Colors tab with 60/30/10 Proportional Brand Bar, Focused Role Blossom default + Full 6-Hex Matrix toggle, Live Harmony Swatch Cards, and Auto-Match All 6 padlock isolation.
- Added 8-blueprint Curated Constraint Remix engine, lean <10ms surgical Auto-Alpha, Pro v2 .folio-pack.json DLC cartridges, and 6-market localization (en/ja/ko/zh-Hans/de/es) with reciprocal hreflang SEO.

Full release history: [CHANGELOG.md](https://github.com/kougami-labs/.github/blob/main/CHANGELOG.md)

---

## Engineering & Privacy Guarantees

- **Zero background network calls on cold load:** Kougami Folio Free and standalone local HTML files run with zero external CDN fonts, zero analytics scripts, and zero phone-home beacons. Manual update checks fetch static `releases.json` only when clicked.
- **Instant hosted updates + offline fallback:** Activated Pro/Studio sessions on [kougamilabs.com/folio](https://kougamilabs.com/folio/) use a network-first PWA cache and signed offline Ed25519 tokens so buyers get new releases automatically online while keeping full offline access and a standalone local ZIP backup.
- **Verifiable builds:** Every Pro and Studio offline HTML release publishes its SHA-256 checksum in [releases.json](https://kougamilabs.com/releases.json) and can be verified offline in Airplane Mode at [kougamilabs.com/#bench](https://kougamilabs.com/#bench).

```text
Kougami Folio v1.2.3 Published SHA-256 Digests
Pro Offline HTML    : 581632e027c46fd634e0f7dae0e37496e144aaa53c4d6a88d0558db5fb1e0480
Studio Offline HTML : 6b7c10ac2cc62a8113c8365700523df951750db8f73837bcbb950427e405125e
```

---

## Upcoming & Open-Source Track

- **Kougami Folio CLI + Local MCP Bridge** *(Queued)* — Headless local rendering bridge for AI agents and automated pipelines on top of Folio's JSON scene graph and CSV batch engine.
- **Kougami Color Spec** *(Wave 2 · Free Web)* — Perceptual OKLCH/WCAG contrast and color-blindness workbench exporting standard JSON into Folio.
- **Kougami File Patcher** *(Open-Source · GitHub)* — Local multi-block diff and patch utility with automatic `.bak` snapshots and SHA-256 verification.

---

[Terms of Service](https://kougamilabs.com/terms/) · [Privacy Policy](https://kougamilabs.com/privacy/) · [14-Day Refund Policy](https://kougamilabs.com/refunds/)
