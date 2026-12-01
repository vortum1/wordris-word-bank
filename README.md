# wordris-word-bank

Public release of the **WORDRIS word bank only** (TR↔EN study pairs).

## What is in this repo

- `chunks/` — playable JSON word chunks (`manifest.json` + `chunk-*.json`)
- `LICENSE` — CC-BY-SA 4.0
- `NOTICE` — required attribution (Wiktionary, CEFR-J, Octanove, FrequencyWords)
- `WORD_DATA_LICENSE.md` — scope boundary (word data vs game code)

## What is NOT in this repo

- WORDRIS game code
- React Native / Expo shell
- WebView HTML game
- Backend / auth / billing code

The game application remains proprietary. Publishing this word bank satisfies
share-alike / attribution expectations for Wiktionary-derived adaptations
**without** open-sourcing the game.

## License & attribution

Licensed under CC BY-SA 4.0. Full attribution is in `NOTICE`.

- **Translation pairs:** adaptation of [Wiktionary](https://en.wiktionary.org/) data (CC BY-SA 4.0),
  extracted via [kaikki.org](https://kaikki.org/). Every pair was reviewed by hand; Turkish compound
  spelling was checked against TDK. Not endorsed by the Wikimedia Foundation.
- **CEFR levels:** The CEFR-J Wordlist Version 1.5, compiled by Yukio Tono, Tokyo University of
  Foreign Studies (free for commercial use with citation), and the Octanove Vocabulary Profile C1/C2 1.0
  by Octanove Labs (CC BY-SA 4.0), via
  [openlanguageprofiles/olp-en-cefrj](https://github.com/openlanguageprofiles/olp-en-cefrj).
- **`ease` field:** English frequency ranks from
  [hermitdave/FrequencyWords](https://github.com/hermitdave/FrequencyWords) (OpenSubtitles 2018, CC BY-SA 4.0).

## Format

See `chunks/manifest.json` for version, totals, and chunk list.
Each word entry includes: `id`, `tr`, `en`, `emoji`, `category`, `categoryTr`, `categoryEn`, `cefr`, `ease`.
