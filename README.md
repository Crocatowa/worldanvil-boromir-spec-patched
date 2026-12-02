# worldanvil-boromir-spec-patched

Community-maintained patches on top of World Anvil's public [Boromir API OpenAPI spec](https://wa-cdn.nyc3.cdn.digitaloceanspaces.com/assets/prod/boromir-documentation/swagger/openapi.yml). Not affiliated with or endorsed by World Anvil — see [NOTICE.md](./NOTICE.md).

## Who this is for

- WA API consumers (Grandmaster+ tier) who want to generate a client and hit failures because the upstream spec has generator-blocking issues.
- Anyone strict-validating WA's spec against OpenAPI 3.0.3 who wants a version that passes.
- Anyone cross-referencing the upstream spec against real API behavior and wanting a starting point that already reflects known runtime shapes.

If you're just calling the API by hand, you don't need this — grab the upstream spec directly.

## What's fixed vs upstream

Full detail lives in [UPSTREAM_ISSUES.md](./UPSTREAM_ISSUES.md). Headline items:

- **Security scheme names contained spaces.** `"User Authentication Token"` and `"Application Key"` are invalid OpenAPI identifiers. Renamed to `UserAuthenticationToken` and `ApplicationKey` with references updated in every parts file.
- **Filename typos.** `parts/manuscript/manuscript-stats-by manuscipt-version.yml` (space + misspelling) renamed to `manuscript-stats-by-manuscript-version.yml`.
- **Commented-out endpoints uncommented.** `/chronicle` and `/world/chronicles` routes were live in the parts files but commented out in the root `openapi.yml`. Uncommented.
- **Missing endpoints authored.** `/folder` (CRUD) and `/world/folders` (POST search) were absent from the upstream spec. `/era` and `/timeline/eras` are not in this spec: those paths return HTML 404 on the public API.
- **Broken response schema references.** Six `parts/responses/*.yml` returned CDN 403 during initial patching. Handled with local response inlining; behavior reconciled against upstream once CDN access was restored.
- **Runtime shape corrections.** Numerous inline schemas patched against captured live-probe responses where the documented shape didn't match reality — see [spec-patch-notes.md](./spec-patch-notes.md) for the full list with root-cause and evidence per item.

## Layout

```
worldanvil-boromir-spec-patched/
├── openapi.yml             ← root bundle
├── parts/                  ← operations + schemas by resource group
│   ├── {group}/            ← e.g. article/, calendar/, folder/, campaign/
│   ├── schemas/            ← cross-group shared schemas
│   └── responses/          ← reusable error responses
├── NOTICE.md               ← license status, attributions, non-affiliation
├── UPSTREAM_ISSUES.md      ← technical description of upstream spec issues this fork addresses
├── spec-patch-notes.md     ← per-patch root cause and evidence
└── README.md               ← this file
```

## How to use

### Generate a client

```bash
# Prereqs: openapi-generator-cli 7.x (any recent 7.x should work)

# Kotlin Feign / Spring Cloud (tested — used by this fork's original consumer)
openapi-generator-cli generate \
    -i openapi.yml \
    -g kotlin-spring \
    --library=spring-cloud \
    --additional-properties=useSpringBoot3=true \
    -o generated/

# Other targets — should work but not verified by this fork's maintainers
openapi-generator-cli generate -i openapi.yml -g typescript-fetch  -o generated/
openapi-generator-cli generate -i openapi.yml -g python-nextgen    -o generated/
```

### Validate the bundle

```bash
# redocly
npx @redocly/cli lint openapi.yml

# openapi-generator's own validator
openapi-generator-cli validate -i openapi.yml
```

Redocly lint reports 0 errors and 0 warnings on this revision. `openapi-generator validate` reports no validation issues. Behavior the spec still cannot fully describe is in [UPSTREAM_ISSUES.md](./UPSTREAM_ISSUES.md).

## What this fork does NOT do

- **Guarantee correctness.** Bugs slip through. If you find one, file an issue.
- **Track upstream automatically.** When WA publishes updates (including their acknowledged API overhaul work), this fork reconciles manually.
- **Provide a client library.** This repo publishes the spec only. Use `openapi-generator` (or your tool of choice) to produce a client.
- **Substitute for reading WA's API license.** See [NOTICE.md](./NOTICE.md).

## Relationship to upstream

- **When WA publishes their API overhaul**: this fork will reconcile. Patches absorbed upstream get retired here; still-open items get carried forward against the new spec.
- **When individual items from [UPSTREAM_ISSUES.md](./UPSTREAM_ISSUES.md) are addressed upstream**: retire the corresponding local patch, note the retirement in `spec-patch-notes.md`.

## Attributions

These projects and people were consulted while patching. None of their code is vendored here. A route or field is in the spec only after a live check.

- **[SoulLink](https://gitlab.com/SoulLink)** — explicit permission to consult and cross-reference.
  - **[pywaclient](https://gitlab.com/SoulLink/world-anvil-api-client)** (Apache 2.0) — the WA-endorsed Python reference client. Used to cross-check endpoint shapes, request bodies, and expected constants where WA's spec was ambiguous or incomplete.
  - **[world-anvil-kotlin-api-client](https://gitlab.com/SoulLink/world-anvil-kotlin-api-client)** — a Kotlin client for the same API. Used as a second reference, particularly for enum values that were hard to surface via live probes alone.
- **[Tillerz](https://github.com/Tillerz)** — **[wa-tools](https://github.com/Tillerz/wa-tools)**, a World Anvil backup tool. It was the lead for the campaign, interactive table, org chart, and calendar routes. Those routes were then checked against the live API.
- **jedi_trem** (Discord) shared `interactive-table.openapi.yml` and `interactive-table.schema.json`. Each claim in those files was checked against the live API. Verified pieces were adopted. Claims the live API rejected were not.

See [NOTICE.md](./NOTICE.md) for World Anvil's ownership of the underlying spec and the license terms that bind downstream use.

## Contributing

Issues welcome. PRs welcome if they include either (a) a captured live-probe response demonstrating the runtime shape, or (b) a cross-reference to pywaclient or WA's own docs. Speculative patches without evidence get closed with a "please attach evidence" note.

Not looking to grow this into a large project — the target lifetime is "until WA's overhaul lands."

## Maintainer

[Crocatowa](https://github.com/Crocatowa). Not affiliated with World Anvil.
