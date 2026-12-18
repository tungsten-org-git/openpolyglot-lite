---
title: OpenPolyglot Lite
emoji: 🗣️
colorFrom: indigo
colorTo: red
sdk: static
pinned: false
license: mit
short_description: Single-file offline Russian and Polish courses A1–C2
---

# OpenPolyglot Lite

**OpenPolyglot Lite** is the one-file build of OpenPolyglot. It contains both complete courses (**Russian** and **Polish**), five skill trainers, Simple Mode, spaced-repetition flashcards, grammar guides and the comparative dictionary inside a single `index.html` file.

- No server, account, key, CDN, or network connection is needed.
- Open `index.html` directly, or use the Hugging Face Space page: https://tungsten-org-openpolyglot-lite.static.hf.space/
- The modular PWA version lives at [`tungsten-org/openpolyglot`](https://huggingface.co/spaces/tungsten-org/openpolyglot).
- Source and rebuild instructions are in the main OpenPolyglot repository. Run `node scripts/build-single.mjs` from the repository root to regenerate `index.html` from Version A.

This Space uses the static SDK. The `sdk: static` entry in the front matter above is required by Hugging Face Spaces; `index.html` is served as the app entry point.

Part of the Tungsten suite. Built by **Tungsten Fern** — X: [@TungstenFern](https://x.com/TungstenFern) — contact: **contact.enforced387@passinbox.com**

Licensed under the MIT License.
