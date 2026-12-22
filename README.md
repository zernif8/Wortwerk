# Wortwerk

A self-contained German vocabulary explorer built from the supplied Goethe V2 Anki deck.

## Run locally

Open `index.html` in a modern browser. Keep the `audio/` directory beside it; the player uses the deck's recordings when available and falls back to the browser's German voice if a clip is unavailable.

## Features

- Search across German headwords, English meanings, example sentences, and conjugation forms
- Filter by part of speech and level
- Browse the verb-form view
- Save words to a local study list (stored in browser local storage)
- Responsive two-pane desktop layout and mobile layout

The embedded dataset contains 5,009 vocabulary entries. `VOCAB_AUDIT.txt` records corrections and data-review flags. The source deck did not include one referenced audio file, so that entry uses the voice fallback.

No external JavaScript packages or build step are required.
