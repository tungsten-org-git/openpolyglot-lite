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

- No server, account, key, CDN, or network connection is needed to open the app.
- Open `index.html` directly, or use the Hugging Face Space page: https://tungsten-org-openpolyglot-lite.static.hf.space/
- The modular PWA version lives at [`tungsten-org/openpolyglot`](https://huggingface.co/spaces/tungsten-org/openpolyglot).
- Source and rebuild instructions are in the main OpenPolyglot repository. Run `node scripts/build-single.mjs` from the repository root to regenerate `index.html` from Version A.

## What Lite is, and what it is not

- **Lite vs PWA:** Lite is one self-contained HTML file. It works offline immediately and needs no install. The PWA (`openpolyglot`) is the modular Version A app: it installs as an app and caches itself with a service worker after the first visit. Both have the same courses, trainers and backup format.
- **Audio:** no audio files are bundled. Pronunciation uses the browser's built-in Web Speech API voices. If no voice exists for the language, the app tells you and shows the transliteration and IPA instead. The Speak trainer uses browser speech recognition where available (it can need a network connection), with an offline phonetic self-check as fallback. Drills without a voice become text-only.
- **Scope:** A1–C2 are structured courses with SRS drills and skill trainers. They support practice and do not replace a teacher, a class or conversation with fluent speakers.

This Space uses the static SDK. The `sdk: static` entry in the front matter above is required by Hugging Face Spaces; `index.html` is served as the app entry point.

Part of the Tungsten suite. Built by **Tungsten Fern** — X: [@TungstenFern](https://x.com/TungstenFern) — contact: **contact.enforced387@passinbox.com**

Licensed under the MIT License.
