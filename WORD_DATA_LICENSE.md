# WORDRIS Word Data License

## Scope boundary (important)

| Asset | License / status |
|-------|------------------|
| Word bank under `src/data/words/chunks/` and derived pair lists under `scripts/data/open-dict-pairs.jsonl` | **CC-BY-SA 4.0** (Wiktionary-derived adaptations) |
| Gold metadata authored for WORDRIS (emoji overrides, CEFR tags, category keys, chunk ids) | WORDRIS selection/structure; still distributed with the bank under the same share-alike notice when bundled with Wiktionary lemmas |
| **Game / app code** (`assets/game/`, `App.tsx`, `src/screens/`, `src/bridge/`, native shell, etc.) | **Not** open-sourced by this file. Proprietary to WORDRIS unless a separate LICENSE at repo root says otherwise. |

Using Wiktionary data does **not** require publishing the game engine or React Native shell.

## Sources (verified 2026-12-01)

| Source | Used for | License / terms | Shipped? |
|--------|----------|-----------------|----------|
| Wiktionary via kaikki.org | TR↔EN pairs (adapted, hand-reviewed) | CC BY-SA 4.0 | Yes (adapted) |
| CEFR-J Wordlist 1.5 (Yukio Tono, TUFS) | CEFR A1–B2 levels, ~1240 headword choices | Free for commercial use **with citation** | Levels only |
| Octanove Vocabulary Profile C1/C2 1.0 (Octanove Labs) | CEFR C1/C2 levels | CC BY-SA 4.0 | Levels only |
| hermitdave/FrequencyWords en_50k (OpenSubtitles 2018) | `ease` rank + CEFR fallback for 617 words + validation | CC BY-SA 4.0 | Rank numbers only |
| hermitdave/FrequencyWords tr_50k | TR validation only | CC BY-SA 4.0 | No |
| TDK Güncel Türkçe Sözlük | Spelling check of Turkish compounds (lookups only, nothing copied) | — | No |

Removed 2026-12-01: **first20hours/google-10000-english** (Google Web Trillion Word Corpus via Norvig). Its license
does not recommend commercial use without an LDC license, so the `ease` rank and the EN allowlist were rebuilt
from FrequencyWords. Do not reintroduce it.

All share-alike sources are CC BY-SA 4.0, so the whole word bank is distributed under CC BY-SA 4.0.

## Word-bank grant

The playable TR↔EN lemma bank is an **adaptation** of bilingual material extracted from [Wiktionary](https://en.wiktionary.org/) via [kaikki.org](https://kaikki.org/) machine-readable dumps, then **filtered** to high-frequency single-token lemmas (EN∩TR frequency lists + sense scoring). A raw dump is never shipped.

- License of Wiktionary text: [CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (and GFDL dual-license upstream).
- You may use, sell, and redistribute the **word bank** commercially **if** you keep attribution and share adaptations of that word data under CC-BY-SA 4.0 (or compatible).
- Monetizing the WORDRIS **application** (paid app, ads, IAP) is allowed; this license does not ban selling the app.

## Attribution (required for the word bank)

Retain roughly this notice wherever the word bank is redistributed (app About / credits, this file, and `manifest.json` provenance fields):

> Word bank: adaptation of Wiktionary data (CC BY-SA 4.0, via kaikki.org), hand-reviewed. CEFR levels: The CEFR-J Wordlist Version 1.5, compiled by Yukio Tono, Tokyo University of Foreign Studies; Octanove Vocabulary Profile C1/C2 1.0, Octanove Labs (CC BY-SA 4.0). Ease rank: hermitdave/FrequencyWords (CC BY-SA 4.0). Licensed CC BY-SA 4.0; copy at https://github.com/vortum1/wordris-word-bank. Not endorsed by the Wikimedia Foundation.

In the app this appears in Account → Yasal (game HTML), on the sign-in screen (`WORD_DATA_ATTRIBUTION_TR`) and in the Terms of Use §5. Full text: `src/data/words/NOTICE`.

## What this is not

- **Not Tureng** or any proprietary bilingual DB (including Kaggle dumps that redistribute Tureng).
- **Not** scraped modern Redhouse / Berlitz / Langenscheidt PDFs from Internet Archive (those editions remain under copyright).
- **Not** FreeDict eng-tur in this build (GPLv2+ avoided to keep the word bank on CC-BY-SA only).
- Frequency allowlists (`en-freq-allowlist.txt`, `tr-freq-allowlist.txt`, both FrequencyWords, CC BY-SA 4.0) are not the translation source and are not shipped. The EN list's rank order feeds the `ease` field. See file headers for provenance.

## Facts vs. databases

Common lemma pairings (e.g. dog ↔ köpek) appear in Wiktionary; WORDRIS adds original packaging (ids, chunks, emoji, CEFR tags, categories) and filters to balloon-playable atomic tokens.

## App Store note

Ship a short in-app credits line for the word bank. Keep game source closed. Prefer also keeping `docs/WORD_DATA_LICENSE.md` and chunk `manifest.json` license fields accurate when redistributing the dataset outside the binary.

## Public GitHub package (recommended before store launch)

Export **only** the word bank (no game code):

```bash
npm run words:export-public
```

Upload the folder `publish/wordris-word-bank/` to a **separate public** repo (e.g. `wordris-word-bank`). Keep the main WORDRIS app repository **private**. Step-by-step: [WORD_BANK_GITHUB.md](WORD_BANK_GITHUB.md).
