# Ascodex — your agents, one panel, your keys

**Ascodex** is a multi-agent control panel for developers and founders. Run
several AI coding agents side by side — OpenCode, Claude Code, local Ollama and
cloud models — from one board, with **your own API keys**. Keys stay yours:
Ascodex does not resell model usage, and a free Google AI Studio key is enough
to start.

- Website: https://ascodex.com
- Web app: https://ide.ascodex.com
- Interactive demo, no registration: https://ide.ascodex.com/demo
- Try in the browser: https://ide.ascodex.com/try
- Latest desktop release: https://github.com/aurora-ember-bio-lab/ascodex-releases/releases/latest

This repository contains **desktop installers and documentation** for Ascodex.
The product source code is not published here.

## Download

| Platform | File | Size |
| --- | --- | --- |
| Linux (AppImage, x86_64) | [IDE-ascodex-2.2.2-linux-x86_64.AppImage](https://github.com/aurora-ember-bio-lab/ascodex-releases/releases/download/v2.2.2/IDE-ascodex-2.2.2-linux-x86_64.AppImage) | 314,589,920 bytes |
| Linux (Debian/Ubuntu .deb, amd64) | [IDE-ascodex-2.2.2-linux-amd64.deb](https://github.com/aurora-ember-bio-lab/ascodex-releases/releases/download/v2.2.2/IDE-ascodex-2.2.2-linux-amd64.deb) | 234,468,648 bytes |
| Windows | coming | — |
| macOS | coming | — |
| Web (no install) | https://ide.ascodex.com | — |

Install steps and SHA-256 checksums: [INSTALL.md](INSTALL.md).
Release notes: [CHANGELOG.md](CHANGELOG.md).

## What Ascodex does

- **One panel for your agent zoo** — multiple agents, one board
  (To do / Doing / Review / Done), chat and board views per conversation.
- **Ready themes under the chat** — 14 one-click starters: five landing pages
  (SaaS dark, Nordic minimal, Arabic RTL, Chinese tech, agency bold),
  a shadcn-style admin dashboard, a 9-slide presentation, an AI agent panel,
  restaurant menu + booking, real-estate listings, courses, an online shop,
  a portfolio/CV and a calculator. Click, adjust the prompt, send.
- **Bring your own key** — Google Gemini free key onboarding built in
  (Settings → add platform → "Get a free key in Google AI Studio"), plus
  DeepSeek, Tencent HY4 Flash, Xiaomi MiMo and other OpenAI-compatible
  providers. You pay the provider directly, or nothing on a free tier.
- **MCP client built in** — connect MCP servers over stdio, SSE or
  streamable HTTP from Settings → Tools → MCP.
- **Editor essentials** — file explorer, Monaco/CodeMirror preview editor,
  git Source Control, project search, diff view, and a desktop terminal in
  your own workspace. "Open with VS Code" is available in the desktop app
  when VS Code is installed.
- **Phone control (direction)** — commanding your agents from Telegram and
  WhatsApp with keys staying on your computer is the product direction;
  channels are being connected step by step.
- **13 interface languages** — English, German, Spanish, French, Brazilian
  Portuguese, Turkish, Arabic, Persian, Hebrew, Japanese, Korean,
  Simplified and Traditional Chinese.

## Pricing

| Plan | Price |
| --- | --- |
| Starter | 7-day free trial, no card required |
| Pro (Europe · UAE · China) | €12/month |
| Pro annual, one payment (Alipay / WeChat Pay route) | €120/year |
| Pro (Latin America) | $7/month |
| Pro (India · Africa) | $5/month |

Details and checkout: https://ascodex.com/pricing.html and the billing page
inside https://ide.ascodex.com. Model usage is paid to your provider with
your own key; Ascodex does not mark it up.

## Security

- Your API keys are yours; the web terminal is intentionally disabled —
  the terminal runs only in the desktop app, in your own workspace.
- Passwords are stored hashed (scrypt), never in plain text, and are never
  visible to us.
- Security scanning for your projects: **Amber Shield** —
  https://github.com/aurora-ember-bio-lab/Amber-Shield-releases and the
  GitHub Action https://github.com/aurora-ember-bio-lab/amber-shield-scan-action
  (dependency CVEs and secret scanning, local-first).
- Report vulnerabilities privately: see [SECURITY.md](SECURITY.md).
  Please never post API keys or passwords in issues.

## Support

- FAQ: [FAQ.md](FAQ.md)
- Bugs and feature requests: GitHub Issues in this repository
- Email: hello@familywhole.com
- More: [SUPPORT.md](SUPPORT.md)

## Licence and attribution

Documentation in this repository is MIT-licensed (see [LICENSE](LICENSE)).
Ascodex desktop binaries are distributed under the terms published at
https://ascodex.com; downloading an installer does not grant source-code
rights. Ascodex is built on the open-source AionUi / AionCore project
(Apache-2.0, https://github.com/iOfficeAI/AionCore) with our own product,
billing, board, themes and provider layer on top.

Ascodex is a product of **Aurora Ember Cyber Bio Lab**, Ireland.
