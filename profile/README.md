# Tractor (`tractorfm`) — Holy Traction OÜ

Independent software studio building privacy-first mobile apps, developer tools, and focused web products — operated by **Holy Traction OÜ** (Estonia).

---

## Mobile Apps

### [HideMine](https://hidemine.app) — Encrypted Hideouts for iPhone, iPad & Android
Encrypted photo, video, document, audio, and Markdown note vaults built around zero-knowledge local encryption and plausible deniability — with no user account and no developer content servers.

- **Cryptography:** AES-256-GCM in 1 MiB authenticated chunks, per-file random keys, Argon2id (128 MiB, 4 iterations, 4 lanes) + device Keychain/Keystore secret via HKDF-SHA256.
- **Open source:** The complete Swift and Kotlin encryption core, with its tests and file format spec, is published under Apache 2.0 at [tractorfm/hidemine-security](https://github.com/tractorfm/hidemine-security).
- **Plausible deniability:** Every valid pattern on a 5 × 5 dot grid opens its own hideout (no "wrong pattern" screen, no vault list), plus a dedicated pressure decoy hideout and an optional playable Snake game disguise.
- **Storage & pricing:** Free for unlimited files and hideouts; optional HideMine Pro (monthly, annual, or one-time Lifetime). Keep hideouts strictly offline on-device or synced encrypted via your own iCloud or Google Drive.
- **Links:** [Website](https://hidemine.app) · [App Store](https://apps.apple.com/app/id6841241818) · [Google Play](https://play.google.com/store/apps/details?id=fm.tractor.hidemine) · [Security Architecture](https://hidemine.app/security/) · [Encryption Core Source Code](https://github.com/tractorfm/hidemine-security) · [Privacy Policy](https://hidemine.app/privacy/) · [iOS Privacy Guides](https://hidemine.app/articles/)

*More mobile apps coming soon.*

---

## Developer Tools & Web Products

- **[Chatcode](https://chatcode.dev)** ([GitHub](https://github.com/chatcode-lab)) — Remote shell and control plane for running terminal AI coding agents (Claude Code, OpenAI Codex, Antigravity CLI, OpenCode, and more) on your own Linux VPS or macOS machine, accessible from any browser and Telegram.
- **[SMBuddy](https://smbuddy.co)** ([GitHub](https://github.com/tractorfm/smbuddy) · [Technical SEO & AEO](https://smbuddy.co/seo-aeo/) · [Security & Ownership](https://smbuddy.co/security/) · [Guides](https://smbuddy.co/articles/)) — Subscription AI integration and personalized AI-built internal tools for small businesses ($6,000/mo flat, pause anytime up to 180 days), deployed 100% inside client-owned accounts and VPS infrastructure (n8n, OpenClaw, chatcode.dev, WhatsApp/Telegram bots, lightweight CRMs, dashboards, SEO/AEO workers).
- **[Neat.link](https://neat.link)** — Clean, minimalist single-page link-in-bio hubs under a short personal URL.

---

## Public Repositories & Technical Writing

- **[tractorfm/smbuddy](https://github.com/tractorfm/smbuddy)** — SMBuddy website, Cloudflare Pages `Accept: text/markdown` middleware, `/llms.txt`, synced JSON-LD, and practical small-business AI automation & AEO guides.
- **[tractorfm/hidemine-security](https://github.com/tractorfm/hidemine-security)** — Source code of HideMine's encryption core in Swift and Kotlin (Apache 2.0), with tests, cross-platform fixtures, the file format spec, and the threat model.
- **[Designing Plausible Deniability on iOS (Dev.to)](https://dev.to/holytraction/designing-plausible-deniability-on-ios-pattern-derived-encrypted-vaults-without-a-master-index-3272)** — Engineering deep-dive into pattern-derived vaults without a master index.
- **[Chatcode Security & Gateway Architecture](https://chatcode.dev/docs/security)** ([Gateway Docs](https://chatcode.dev/docs/gateway)) — Outbound-only WebSocket gateway, real `tmux` session persistence, and honest trust boundaries for remote Claude Code & Codex.
- **[chatcode-lab/chatcode-protocol](https://github.com/chatcode-lab/chatcode-protocol)** — Public Chatcode wire-protocol JSON Schemas, binary PTY frame spec, and security/trust model (MIT).
- **[chatcode-lab/claude-safe-hooks](https://github.com/chatcode-lab/claude-safe-hooks)** — Zero-dependency Claude Code safety presets, `PreToolUse` guardrails, `PermissionRequest` phone/Telegram notifications, and `tmux` launcher (MIT).
- **[Why We Wrapped tmux & Built a Transcript-Driven Telegram Bridge (Dev.to)](https://dev.to/holytraction/why-we-wrapped-tmux-and-built-a-transcript-driven-telegram-bridge-for-running-claude-code-and-3jp4)** — Architecture deep-dive on running Claude Code and Codex remotely without vendor lock-in.

---

## Contact

- HideMine inquiries & security reports: `hey@hidemine.app`
- General: [tractor.fm](https://tractor.fm)
