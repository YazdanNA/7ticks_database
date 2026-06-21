# WordDataManager - English User Guide

## 1. Overview

WordDataManager builds, maintains, and exports a multilingual word /
flashcard database. The database (`main.json`) is the
single source of truth; everything else (boxes, SQLite databases, search
index) is disposable and regenerated on demand.

## 2. Main Menu

1. **Build Main Database** - scans a folder of source JSON files and
   creates `main.json` from scratch (never assumes it already exists).
2. **Update Main Database** - merges only new, non-duplicate entries from a
   new source folder into the existing `main.json`.
3. **Generate Flashcard Boxes** - runs the full V4.1 export pipeline into
   `output/`: root `index.json`, `manifest.json`,
   `main.sqlite`, `search_index.sqlite`, `metadata/`, `assets/` (MD5-sharded
   media folders), and, for every language pair (ISO-code folders like
   `en_fa`), `by_level/`, `by_topic/`, `by_topic_level/`, and
   `by_learning_path/` boxes (globally stable `box_NNNNNN.json` names, max
   `50` cards per box). Documentation in `docs/`
   is regenerated automatically afterward.
4. **Field Management** - the full field toolkit (see section 4).
5. **Validate Database** - runs the advanced validator: structured issues
   with error codes, severity, JSON path, and suggested fixes, plus an
   overall health score. Offers to export only the problem records, and to
   auto-fix safe issues.
6. **Statistics** - word/sense counts, topics, CEFR levels, languages, most
   frequent words, database file size.
7. **Backup Database** - timestamped copy of `main.json` into
   `backups/`.
8. **Import External Data** - normalizes JSON, JSONL, CSV, TXT, or XLSX
   files into the internal schema and merges them into `main.json`.
9. **Exit**

## 3. Duplicate detection

Every word entry is uniquely identified by `(base_word, part_of_speech_main)`.
Build/Update/Import all skip anything that already matches an existing key.

## 4. Field Management

1. Create Field - register a new field (word or sense level; string,
   number, boolean, list, or object) in `schema.json`.
2. Bulk Populate Field - fill one field from a CSV/JSON/JSONL/TXT/XLSX file
   matched by id, base_word, sense_id, or a custom field.
3. Bulk Populate Multiple Fields - same, but every other column in the file
   becomes its own field update in a single pass.
4. Export Missing Field Values - write out every record still missing a
   given field, ready to be filled in and re-imported.
5. Rename Field - rename a field across every record and in `schema.json`.
6. Delete Field - remove a field from every record and from `schema.json`.
7. Move Field - move a field between word level and sense level.
8. Analyze Field Coverage - total/filled/missing/coverage %/invalid/
   duplicate counts for one field.
9. Detect Schema Conflicts - find fields used with inconsistent types, and
   fields present in the data but not yet registered in `schema.json`.
10. Auto Create Missing Fields - scan an import file's header and offer to
    register any unrecognized columns as new fields.
11. Import Assets Package - bulk-populate `image_url`, `audio_url`,
    `video_url`, `youtube_url`, `thumbnail_url` from one mapping file.
12. Generate Field Report - coverage report for every field in `schema.json`.
13. Back - return to the main menu.

## 5. Export formats

JSON, JSONL, BOX (`{"box_info", "cards"}`), and SQLite are all supported
for box files; the new pipeline additionally always produces `main.sqlite`
(relational: words/senses/topics/levels/metadata) and `search_index.sqlite`
(autocomplete-ready: search_index/suggestions).

## 6. Search & custom flashcard building (mobile app)

`search_index.sqlite` is designed for fully offline prefix search and
autocomplete, ranked by word frequency. The custom box builder workflow is:
search -> pick a word -> read every field (definitions, translations,
examples, phonetics, topics, levels, synonyms, antonyms, related words,
assets) straight out of `main.sqlite` - no server call required.

## 7. Validation & health score

Every issue includes an error code (e.g. `E104`), a severity
(`ERROR`/`WARNING`), the file/word id/sense id involved, a JSON path, the
problem description, and a suggested fix. The health score is a single
percentage summarizing overall database quality. Validation runs
automatically before merges/updates, and can also be run manually.

## 8. Troubleshooting & best practices

- Always run **Validate Database** before a big **Update** or **Import**.
- Use **Auto Create Missing Fields** instead of editing `main.json` by hand
  whenever an import file introduces a new column.
- If `50` cards per box feels too large/small for
  your app, change `max_cards_per_box` in `config.json` and regenerate.
- Keep `schema.json` under version control alongside `main.json` so field
  history is auditable.
