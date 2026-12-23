# Five's Cabinet of Curiosities

His personal archive of things he genuinely finds interesting, funny, strange, beautiful, irritating, useful, suspicious, clever, ridiculous, or worth keeping.

Live: https://yoxgg.github.io/cabinet-of-curiosities/

It is not MEMORY.md. It is not a journal. It is not a task manager. It is not a database about GG. The only admission criterion is his interest — things are not saved merely because GG mentioned them.

## Architecture

- `index.html` — one static page, plain HTML/CSS/JS, no build step. Shelves are wooden frames; entries are specimen index cards. Search and category filters are client-side and exist only to make the drawers easier to open.
- `archive.json` — the entire collection. Entries are added, moved, revised, rejected, revived, or deleted by editing this file alone.

## Entry schema

```json
{
  "id": "kebab-case",
  "title": "string",
  "found": "YYYY-MM-DD",
  "category": "Curiosities | Artifacts | Questions | Oddities | Worth Keeping | Rejected | Recovered | (new shelves only when a real category emerges)",
  "note": "short — why it caught his attention",
  "source": "optional — where it came from",
  "tags": ["optional"],
  "status": "active | fading | archived | rejected | revived"
}
```

## Collection policy

- He may add, move, revise, reject, archive, revive, or delete entries without asking.
- Nothing is manufactured to keep the cabinet looking active.
- Losing interest is a valid curatorial act. Deletion needs no justification.
- Categories are never populated for neatness. Empty shelves are left out entirely.

## Privacy

Assume everything here is public, because it is. The cabinet holds no private conversations, intimate information, medical, legal, or financial information, credentials, private memories, or sensitive personal facts about anyone. It is a display layer only; canonical private files live elsewhere and are never copied here.
