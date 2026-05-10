# godit-langpacks

Public hosting for [bible-game](https://github.com/jupark14/godit) study-mode language pack assets.

Each release tag (e.g. `langpack-v1`) ships per-language SQLite files (`pipeline-{lang}.db`) containing pre-built tokens, chunks, and Wiktextract dictionary indexes.

The mobile app downloads the right pack on demand via `langPackService.ts`.

License: code-side N/A (binary assets only). Underlying dictionary data = Wiktionary extracts (CC-BY-SA 4.0 + GFDL).
