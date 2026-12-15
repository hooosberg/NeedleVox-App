<p align="center">
  <img src="assets/app-icon.png" alt="NeedleVox App Icon" width="128" />
</p>

<h1 align="center">NeedleVox (轻声说)</h1>

<p align="center">
  <strong>~3.2 MB Native macOS Offline Voice Input Built for Vibe Coding</strong><br />
  Apple Neural Engine On-Device Speech · 1s Liquid Glass Preview · Lazy 3-Corpus Memory · Zero Subscriptions
</p>

<p align="center">
  <a href="https://needlevox.hooosberg.com/">Official Website</a> ·
  <a href="https://needlevox.hooosberg.com/compare">2026 Comparison</a> ·
  <a href="https://needlevox.hooosberg.com/downloads/needlevox/NeedleVox.dmg">Download v0.5.3 (~3.6 MB Notarized DMG)</a> ·
  <a href="https://needlevox.hooosberg.com/pricing">Early Bird Lifetime ($24.99)</a> ·
  <a href="https://github.com/hooosberg/SOP.md">SOP.md Theory</a> ·
  <a href="https://github.com/hooosberg/tedcub">Tedcub</a> ·
  <a href="docs/README.zh-CN.md">简体中文</a>
</p>

> [!NOTE]
> **Official Releases, Documentation & Issue Tracker (Closed-Source Software)**: This public repository hosts notarized macOS `.dmg` releases, product documentation, and issue tracking for **NeedleVox**. The native Swift application source code is proprietary and maintained privately.

---

**NeedleVox** is an ultra-lightweight (**~3.2 MB** `.app`, **~3.6 MB** notarized `.dmg`, **~20 MB** idle / **~75–135 MB** active RAM) native Swift macOS voice input app engineered specifically for developers, writers, and **Vibe Coding** workflows on Apple Silicon Macs (M1/M2/M3/M4).

Heavy local Whisper/LLM wrappers require 0.5–3 GB model downloads and 1–3 GB of RAM right when your IDE, Docker, and AI coding agents need memory most; cloud Electron dictation tools charge $144+/year and require constant internet access. Built-in macOS Dictation leaves raw filler words, stutters, and broken technical jargon untouched. **NeedleVox bridges the gap**:

- **Zero Bundled Gigabytes (~3.2 MB App · ~20 MB Idle RAM):** Runs directly on Apple's on-device neural speech architecture—leaves your RAM free for Cursor, Xcode, Claude Code, Codex, and local dev servers.
- **1-Second Live Liquid Glass Preview + Clean Single-Shot Paste:** Hold your shortcut (default `Left ⌥ Option`, or double-tap for hands-free) to watch your cleaned words roll smoothly inside a dark Liquid Glass capsule, then release for one crisp paste into any focused input—without polluting your clipboard history.
- **Millisecond Real-Time Speech Cleaning:** Strips filler words, hesitations, stutters, and personal verbal tics while applying your multi-to-one technical vocabulary corrections instantaneously with zero network round-trips.
- **Lazy 3-Corpus Slime-Mold Memory (Zero Built-In LLM Bloat):** Instead of embedding a heavy local model or charging monthly API fees, NeedleVox stores three plain-text local files per language (`raw_corpus.txt`, `negative_corpus.json`, `positive_corpus.json`) with automatic hot/warm/cold hit-decay scoring and 20-version history backups. Every couple of weeks, click **Copy AI Optimization Prompt** and paste it into your existing AI agent (Claude Code, Codex, Antigravity, Cursor)—your agent refines your rules directly on disk, and NeedleVox hot-reloads instantly.
- **100% Offline & Privacy-First:** No audio saved, no cloud uploads, no account required. Supports **10 UI languages** and **14 isolated offline voice packs**.

---

## 2026 Honest Comparison: NeedleVox vs. Major Mac Voice Input Tools

*Installer sizes measured directly from official 2026 Apple Silicon downloads (MiB); RAM, privacy, and pricing calibrated against public 2026 documentation.*

| Product | App & Installer Size | Memory Footprint (RAM) | Privacy & Audio Routing | Personal Vocabulary Evolution | Pricing Model |
|---|---|---|---|---|---|
| **NeedleVox (This App)** | **~3.2 MB app (`~3.6 MB` DMG)** | **~20 MB idle (~75–135 MB active)** | **100% Local Offline (no account, 0 audio saved)** | **Plain-text 3-corpus + BYO AI agent (20 snapshots)** | **30-day full trial · $24.99 Early Bird (3 Macs)** |
| **macOS Built-in Dictation** | Built into macOS | On-demand (no idle daemon) | On-device (modern Apple Silicon) | No custom rules (keeps raw fillers) | Free (built-in) |
| **Typeless** | ~215 MB DMG (Electron + Swift) | Hundreds of MB (Electron) | Cloud real-time (zero-retention policy; online only) | Personal dictionary & tone sync (account) | Limited free tier · $12/mo yrly or $30/mo · $200 Ultra |
| **Wispr Flow** | ~320 MB DMG (Electron) | Hundreds of MB (Electron) | Cloud real-time (online; opt-out training on Pro) | Cloud-synced dictionary (account) | Limited free tier · $12/mo yrly or $15/mo |
| **Superwhisper** | ~46 MB zip + 0.5–3 GB models | 1–3 GB w/ local models | Local offline or optional cloud | Custom vocabulary & prompt modes | Free local tier · $8.49/mo, $84.99/yr, or $249.99 |
| **VoiceInk** | ~40 MB DMG + 0.5–3 GB models | ~150–300 MB idle; 0.8–2.5 GB local | 100% local offline (optional cloud LLM) | Custom words & replacements (opt. LLM) | 7-day trial · $25–$49 one-time (1–3 Macs; GPL OSS) |
| **FlashSay (闪电说)** | ~44 MB DMG + local speech model | ~100+ MB idle; GBs w/ local LLM | Local-first speech / optional cloud LLM | Personal dictionary, knowledge base & skills | Free 0.5h/mo (BYO-key) · Pro from ¥19.9/mo |

Full localized breakdown: [https://needlevox.hooosberg.com/compare](https://needlevox.hooosberg.com/compare)

---

## Pricing & 30-Day Full Free Trial

Every download includes a **complete 30-day offline free trial**—no credit card, no sign-up, zero locked features:

| Plan | Price | Devices | License Terms |
|---|---|---|---|
| **Free Trial** | **$0 / 30 Days** | 1 Mac | All features unlocked offline |
| **Personal Pro (Lifetime)** | **$24.99 Early Bird** *(Reg. $49)* | Up to **3 Macs** | One-time purchase · Offline Ed25519 verification · 14-day unconditional refund |
| **Team / Studio (Lifetime)** | **$69 Early Bird** *(Reg. $129)* | Up to **10 Macs** | One-time purchase · Commercial & team seats · 14-day unconditional refund |

---

## Download & Verification (`v0.5.3` · Build `10`)

- **Homebrew (recommended):**
  ```bash
  brew install --cask hooosberg/tap/needlevox
  ```
- **System Requirements:** macOS 26.0+ (Apple Silicon M1 / M2 / M3 / M4)
- **Official Direct Download:** [https://needlevox.hooosberg.com/downloads/needlevox/NeedleVox.dmg](https://needlevox.hooosberg.com/downloads/needlevox/NeedleVox.dmg)
- **GitHub Release Mirror:** [Releases v0.5.3](https://github.com/hooosberg/NeedleVox-App/releases/latest)
- **Signing & Notarization:** Signed with Apple Developer ID (Hooosberg Studio) and notarized + stapled by Apple
- **SHA-256 (`NeedleVox.dmg` · `3,729,873` bytes / `~3.56 MiB`):**
  ```text
  f6ce90d1799e9f17bc05bbf977e3f115e2fa9d92ef14090b7ab3ae27d840f78a
  ```

---

## Powered by SOP.md Long-Term Memory · Companion Ecosystem

How does NeedleVox evolve your personal technical vocabulary in **~3.2 MB** without bundling a 2 GB local LLM? Its **Lazy 3-Corpus Slime-Mold Memory** is a direct real-world implementation of **[SOP.md](https://github.com/hooosberg/SOP.md)** — storing memory as inspectable plain-text files on disk, pruning stale noise through time-decay scoring, and letting your existing AI agent refine rules on demand. Click an icon below to visit the theoretical foundation or its sibling desktop workbench:

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/hooosberg/SOP.md">
        <img src="https://raw.githubusercontent.com/hooosberg/SOP.md/main/docs/assets/sop-md-icon.svg" alt="SOP.md" width="72" height="72" />
      </a><br />
      <strong><a href="https://github.com/hooosberg/SOP.md">SOP.md</a></strong><br />
      <sub>Theoretical Foundation &amp; Open Spec</sub><br /><br />
      <sub>The plain-text workflow contract and bounded time-decaying routing specification (<code>trails.log</code> + <code>run.yaml</code>) that inspired NeedleVox's lightweight long-term memory design.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/hooosberg/tedcub">
        <img src="https://raw.githubusercontent.com/hooosberg/tedcub/main/docs/assets/tedcub-icon.png" alt="Tedcub" width="72" height="72" />
      </a><br />
      <strong><a href="https://github.com/hooosberg/tedcub">Tedcub</a></strong><br />
      <sub>Sibling Open-Source App · Desktop Chat OS</sub><br /><br />
      <sub>Another app built on the same <code>SOP.md</code> philosophy — a local-first, 10-second BYO-AI desktop workbench with multi-agent task mindmaps and segmented long-term memory (pairs cleanly with NeedleVox's AI corpus optimization workflow).</sub>
    </td>
  </tr>
</table>

---

## Quick Links

- **Official Website:** [https://needlevox.hooosberg.com/](https://needlevox.hooosberg.com/)
- **Pricing & One-Time License:** [https://needlevox.hooosberg.com/pricing](https://needlevox.hooosberg.com/pricing)
- **User Guide & AI Corpus Workflow:** [https://needlevox.hooosberg.com/guide](https://needlevox.hooosberg.com/guide)
- **Privacy Policy:** [https://needlevox.hooosberg.com/privacy](https://needlevox.hooosberg.com/privacy)
- **Issue Tracker & Feedback:** [GitHub Issues](https://github.com/hooosberg/NeedleVox-App/issues)
- **Support:** `support@hooosberg.com`

> *Note: This repository contains public documentation, issue tracking, and notarized releases only. NeedleVox application source code is proprietary and closed-source.*
