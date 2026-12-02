# World Anvil API notes (reverse-engineered)

GM-side reference for the World Anvil features that the official Boromir spec leaves out. Each feature has an OpenAPI
file (`*.openapi.yml`: endpoints) and a JSON Schema file (`*.schema.json`: the records). `features.yml` lists every
advanced feature with its entity class, embed code, API coverage, and the tool in this repo that handles it.

| Feature | Files | Boromir (public API) | Where the rest lives |
|---|---|---|---|
| Interactive Tables | `interactive-table.*` | full CRUD (unlisted) | n/a |
| Chronicles | `chronicle.*` | record only: create, read, list, delete | Chronos service (timelines, events, maps, markers, calendar) |
| Campaign Manager | `campaign.*` | read: `campaign`, `world/campaigns`, `user/campaigns` (unlisted) | Aboleth: sessions, characters |
| Content Trees | `content-tree.*` | read: `orgchart`, `world/orgcharts` (unlisted) | website forms (tree items) |
| Diplomacy Webs, Family Trees | `relationships.*` | none | `/api/world/<id>/diplomacy.json`, `relationships.json`; Aboleth |
| Studio: Random Generators, Article Templates, Map Pins, Sheets; Discussion Boards; To-dos | `studio.*` | routes exist: `generator`, `template`, `custom_article_template`, `board`, `todo` and their lists | website forms |

`samples/` holds sanitized real responses (user ids and the campaign join code removed). The test validates the
schemas against them:

```
.venv/bin/python tools/test_wa_api_schemas.py
```

## How these were found (2026-11-28)

- **Boromir probes.** A GET with a dummy id returns `resource_not_found` (JSON) when the route exists, and an HTML 404
  page when it doesn't. List routes were checked the same way with `POST world/<plural>`. Records were read at
  granularity -1 to 3. Everything was read-only, except one private scratch chronicle: it was created, read, and then
  deleted, and the delete was confirmed by a 404.
- **The website's own code.** The world editor ("Athena", `prodromos` bundle) calls an internal API, **Aboleth**
  (`/api/internal/aboleth/`), with the browser session. Chronicles run in a separate app, **Chronos**
  (`chronos.js` and `server.chronos.docker.worldanvil.com/api/v1`). Diplomacy Webs are drawn by `clotho.js` and Family
  Trees by `rhea.js`. Routes and field names were read from these public scripts and confirmed against the traffic of
  ordinary page loads in the logged-in Chrome (`tools/wa_browser/`).
- **World Anvil's in-page guides** for Random Generators, Routers, and Templates (payload formats and BBCode tags).

Every field is marked as either *observed* (seen in a real response) or *bundle* (read from client code). Bundle fields
have certain names and verbs, but their server-side validation is unknown.

## Rules for using this

- **Script only Boromir.** It is the licensed API (no commercial use; don't bypass guild locks). Aboleth, Chronos, the
  `/api/world/*.json` feeds, and the website forms are World Anvil's private backend: session cookies, CSRF tokens, and
  no stability promise. They are documented here so that our data can be shaped to fit them (kits, imports, checks).
  They are not a target for tools.
- **New Boromir writes need a dry run and the user's OK.** Untested so far: `PATCH chronicle` fields, and create or
  update for `orgchart`, `campaign`, `generator`, `template`, `board`, `todo`. The test chronicle showed that WA strips
  punctuation from titles on create.
- **Campaign `accessCode`** is the player join code. Never publish or commit it.

## Corrections to earlier notes

- Content Trees *do* have Boromir records (`orgchart`), but their items don't.
- Campaigns *are* in Boromir (`campaign`, read). No session endpoint is public.
- Chronicles are `entityClass: Chronicle`, not `Era` as the patched community spec says. Their content lives in Chronos.
- `POST world/blocks` lists statblocks, but only the ones outside the uuid folders (13 Torg, 33 5E). Statblock ids
  still come from the sync state.
- Boromir `era` and `timeline/eras` now answer 404. World eras reach Chronicles through the world record.
