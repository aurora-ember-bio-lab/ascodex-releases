# Installing Ascodex desktop

Current release: **v2.2.2 (Linux)** —
https://github.com/aurora-ember-bio-lab/ascodex-releases/releases/tag/v2.2.2

No install needed for the web version: https://ide.ascodex.com
(demo without registration: https://ide.ascodex.com/demo).

## Linux — AppImage (any distribution, x86_64)

```bash
chmod +x IDE-ascodex-2.2.2-linux-x86_64.AppImage
./IDE-ascodex-2.2.2-linux-x86_64.AppImage
```

## Linux — .deb (Debian / Ubuntu, amd64)

```bash
sudo apt install ./IDE-ascodex-2.2.2-linux-amd64.deb
```

## Verify your download (SHA-256)

```bash
sha256sum IDE-ascodex-2.2.2-linux-x86_64.AppImage IDE-ascodex-2.2.2-linux-amd64.deb
```

Expected:

```text
2dc6d24319b26f6fb3c14ef16c902f82730ca9955f3ba9f6cff189cd00afc321  IDE-ascodex-2.2.2-linux-x86_64.AppImage
ac89db3dd85bf1883473ffc9c3be1cd9dedef0eb6f697d61d05926c7cc644755  IDE-ascodex-2.2.2-linux-amd64.deb
```

## Windows and macOS

Installers are in preparation. Until they land, use the web version at
https://ide.ascodex.com — same account, same agents.

## First start

1. Create an account at https://ide.ascodex.com (Starter is a 7-day free
   trial, no card required).
2. Add a model key: Settings → add platform. The free route is Google
   Gemini — "Get a free key in Google AI Studio", paste the key, test it.
3. Pick a ready theme under the chat (landing, admin, presentation, …)
   or just describe what you want to build.
