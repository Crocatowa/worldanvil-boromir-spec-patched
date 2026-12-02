# Spec Patch Notes

Per-discovery evidence log for the patches applied in this fork. Each entry documents the symptom, root cause, local fix, and a recommendation for correction at source. Companion to [UPSTREAM_ISSUES.md](./UPSTREAM_ISSUES.md), which catalogues the same issues at a higher level with priority tiering.

Entries are chronological — earlier discoveries surface later ones as they're fixed. Cross-references between entries indicate related bugs found while working through the layers.

Discoveries 1–12 are the July 2026 pass. Discovery 13 is the December 2026 live pass. Where an earlier entry says an image key or the image endpoints are still blocked, Discovery 13 is the later result.

## References and credits

These sources were leads. Nothing from them is copied into this repo. A route or field is in the spec only after a live check.

- [SoulLink](https://gitlab.com/SoulLink), with explicit permission to consult and cross-reference: [pywaclient](https://gitlab.com/SoulLink/world-anvil-api-client) (Apache 2.0) and [world-anvil-kotlin-api-client](https://gitlab.com/SoulLink/world-anvil-kotlin-api-client).
- [Tillerz](https://github.com/Tillerz), [wa-tools](https://github.com/Tillerz/wa-tools). A World Anvil backup tool. It was the lead for the campaign, interactive table, org chart, and calendar routes. Those routes were then checked live.
- jedi_trem (Discord) shared `interactive-table.openapi.yml` and `interactive-table.schema.json`. Each claim was checked live. Verified pieces were adopted. Claims the live API rejected were not.

---

## Discovery 1 — `parts/blocktemplate/schemas/blocktemplate.yml`: missing `allOf:` wrapper on four schemas

### Symptom
- `openapi-generator validate` fails hard with
  `java.lang.ClassCastException: ArrayNode cannot be cast to ObjectNode`
  before any codegen work runs.
- `openapi-generator generate --skip-validate-spec` then fails downstream on
  `readBlockTemplate_200_response` with an NPE in `toModelName` (the `oneOf`
  ends up referencing broken composed schemas).
- `redocly` accepts the broken shape silently, which is why bulk-lint passes
  did not catch it.

### Root cause
Four top-level schemas declare a raw YAML sequence instead of an object:

```yaml
BlockTemplateExtended:
  - $ref: '#/BlockTemplate'
  - type: object
    ...
```

Valid OpenAPI 3.0.3 requires the schema value to be a JSON object; the array
must sit under a composition keyword (`allOf`, `oneOf`, `anyOf`). Compare with
the correct pattern used earlier in the same file (`BlockTemplateReturnRef`,
`BlockTemplate`):

```yaml
BlockTemplateReturnRef:
  allOf:
    - $ref: '#/BlockTemplateRef'
    - type: object
      ...
```

Affected schemas: `BlockTemplateExtended`, `BlockTemplateFull`,
`BlockTemplateUpdate`, `BlockTemplateCreate`.

### Local fix
Added the missing `allOf:` header (and shifted indentation of the array
entries by +2 spaces) for all four schemas.

### Recommendation
Fix at source. This is a P0 spec bug: the file fails strict OpenAPI 3.0.3
parsing and blocks every mainstream code generator. Include the four
affected schema names and the minimal reproducing snippet when re-raising
upstream.

---

## Discovery 2 — `parts/user/schemas/user.two.yml:82`: `type: int32` (invalid OpenAPI primitive type)

### Symptom
- Generator warning: `Unknown type found in the schema: int32. To map it,
  please use the schema mapping option (e.g. --schema-mappings in CLI)`.
- Not a hard failure, but produces a client where `User.onboardingProgress`
  falls back to `kotlin.Any` (or equivalent) instead of a proper integer.

### Root cause
OpenAPI 3.0.3 primitive types are `integer|number|string|boolean|array|object`.
`int32` is a **format**, not a **type**. The correct combination is
`type: integer, format: int32`.

### Local fix
Changed:

```yaml
onboardingProgress:
  type: int32
```

to:

```yaml
onboardingProgress:
  type: integer
  format: int32
```

### Recommendation
Fix at source. Schema-quality bug. Same pattern is worth grepping upstream
to catch any siblings.

---

## Discovery 3 — `parts/map/schemas/markergroup.update.yml:18`: mis-indented `format: uuid`

### Symptom
- `openapi-generator validate` fails with a Jackson deserialization error:
  `An exception was thrown while trying to deserialize the contents of
  ./parts/map/schemas/markergroup.update.yml into type class
  io.swagger.v3.oas.models.media.Schema`.
- `redocly` accepted the shape silently.

### Root cause
`format: uuid` was indented as a sibling of `id:` under
`subscribergroups.items.properties`, turning it into a bogus property named
`format` with a string value `uuid`. Property values under `properties:` must
be schema objects, so the parser rejected the string.

Original (broken):

```yaml
subscribergroups:
  type: array
  items:
    type: object
    properties:
      id:
        type: string
      format: uuid          # <-- sibling of `id:`, not a child
```

### Local fix
Indented `format: uuid` by +2 spaces so it becomes a child of `id:`.

### Recommendation
Fix at source. Common upstream failure mode; worth grepping other WA
schemas for similar patterns.

---

## Discovery 4 — `parts/block/schemas/block.yml:76`: `type: yaml` (invalid OpenAPI type)

### Symptom
- Generator warning: `Unknown type found in the schema: yaml. To map it,
  please use the schema mapping option (e.g. --schema-mappings in CLI)`.
- Not a hard failure, but produces incorrect Kotlin types for `Block.dataParser`
  (falls back to `kotlin.Any`).

### Root cause
Same pattern as Discovery 2: `yaml` is a **format**, not a **type**. Compare
with `Block.textualdata` two properties below in the same file, which uses the
correct combination `type: string, format: yaml`.

### Local fix
Changed:

```yaml
dataParser:
  type: yaml
```

to:

```yaml
dataParser:
  type: string
  format: yaml
```

### Recommendation
Fix at source. Schema-quality bug. Bundle with Discovery 2 as a class of
"type vs. format confusion" issues.

---

## Discovery 5 — `parts/notebook/schemas/note.{create,update}.yml`: `type: number` with `format: int32`

### Symptom
- Generator warning: `Unknown format int32 detected for type number.
  Defaulting to number`.
- Produces `Double` (or platform equivalent) instead of `Int` for the affected
  `weight` field on notes.

### Root cause
`format: int32` is only valid for `type: integer`. The correct declaration is
`type: integer, format: int32`. Compare with `isSelected:` on the very next
lines in both files, which uses the correct pattern.

### Local fix
Applied the same change to both `note.create.yml` and `note.update.yml`:

```yaml
weight:
  type: integer
  format: int32
```

### Recommendation
Fix at source. Schema-quality bug in the same class as Discoveries 2 and 4.

---

## Discovery 6 — `parts/variable/schemas/variablecollection.yml`: `VariableCollectionCreate` raw-array (same class as Discovery 1)

### Symptom
- Same `ArrayNode cannot be cast to ObjectNode` from `openapi-generator validate`
  after Discovery 1 was fixed.

### Root cause
Same missing-`allOf:` wrapper pattern as Discovery 1, but nested one level
differently:

```yaml
VariableCollectionCreate:
  - allOf:
      - $ref: '#/VariableCollectionUpdate'
      - type: object
        ...
```

An outer array (one element) containing an `allOf`. The outer array is
invalid; the `allOf` should be the direct value.

### Local fix
Dropped the outer array wrapper and de-indented by 2 spaces:

```yaml
VariableCollectionCreate:
  allOf:
    - $ref: '#/VariableCollectionUpdate'
    - type: object
      ...
```

### Recommendation
Fix at source. Group with Discovery 1 as the same class of spec bug. Two
independent occurrences across the spec suggest this was a common
authoring/export mistake.

---

## Discovery 7 — `parts/timeline/schemas/history.category.schema.yml`: broken nested-`properties` structure

### Symptom
- Jackson deserialization error from `openapi-generator validate`:
  `An exception was thrown while trying to deserialize the contents of
  ./parts/timeline/schemas/history.category.schema.yml into type class
  io.swagger.v3.oas.models.media.Schema`.

### Root cause
The file's structure was mangled. Original:

```yaml
type: object
title: History Category Schema
properties:
    type: object          # <-- errant nested `type: object`
    properties:           # <-- errant nested `properties:`
      id: ...
```

Under the outer `properties:`, values must be schema objects keyed by
property name. Instead there was a bare `type: object` and an inner
`properties:` — the parser can't map that to a `Map<String, Schema>`.

### Local fix
Removed the errant inner `type: object`/`properties:` and re-indented the
actual field definitions to be direct children of the outer `properties:`.

### Recommendation
Fix at source. This is not a class-of-bugs — it looks like a one-off
editing accident — but it silently produced a garbage schema.

---

## Discovery 8 — `parts/timeline/chronicle.yml`: Postman-export leaks + missing response schemas

### Symptom
- `openapi-generator generate` crashed with a `titleCase("")` NPE on the
  `createChronicle` operation. `redocly` accepted the file silently.

### Root cause
Multiple issues in a single operation, all pointing to the file being an
unedited Postman/Insomnia collection export:

1. **Empty-name query parameter**: `- name: ''` — the empty string is what
   crashes the generator's model-name synthesis.
2. **Auth headers declared per-operation**: `x-application-key` and
   `x-auth-token` were repeated in each operation's `parameters:`. These
   are global auth headers and belong in `components.securitySchemes`, not
   inline per-operation.
3. **Missing response schemas**: `readChronicle` and `createChronicle` had
   `'200':` blocks with only a description, no `content:`/`schema:`.
4. **Postman template literals in `example:` fields**: `'{{worldId}}'` and
   `'{{x-application-key}}'` — cosmetic but clearly leaked from Postman.

### Local fix
Rewrote the two affected operations:
- Dropped the empty-name parameter and the auth headers.
- Added `content: application/json: schema: $ref:
  'schemas/chronicle.ref.yml'` to both 200 responses.
- Cleaned up the `createChronicle` requestBody to an inline schema with
  proper `required` markers on `title` and nested `world.id`, matching the
  shape validated against live probes for Calendar (see Discovery 8 sibling
  patterns).
- Removed the Postman `{{...}}` example literals.

### Recommendation
Fix at source. WA appears to author these endpoint files from Postman
exports without sanitisation. Flag the pattern (empty-name parameters,
per-op auth headers) so any similar siblings across the spec can be
caught.

---

## Discovery 9 — 10 files with the same Postman-leak `- name: ''` pattern (bulk)

### Symptom
- Same `titleCase("")` crash as Discovery 8, but on operations across ten
  additional files:
  - `parts/manuscript/manuscript.yml`
  - `parts/manuscript/manuscript-{beat,bookmark,label,part,plot,stat,tag,version}.yml`
  - `parts/variable/variable.yml`

### Root cause
Every one of these files had a `PUT` operation with an identical bogus
parameters block:

```yaml
    parameters:
      - name: ''
        in: query
        schema:
          type: string
          example: ''
    requestBody:
```

Identical enough across ten files that this is clearly a template artifact
from the same export tool used in Discovery 8.

### Local fix
Batch-removed the entire bogus `parameters:` block from all ten files. The
create operations already had proper `requestBody:` blocks, so no other
structural changes were needed.

### Recommendation
Fix at source. Bundle with Discovery 8. Providing WA with the file list
lets them verify their export pipeline drops these artifacts.

---

## Discovery 10 — WA's date envelope collides with generator's built-in `Date → LocalDate` mapping

### Symptom
Running a generated `kotlin-spring --library=spring-cloud` client against
live WA responses, every model containing an `updateDate` field failed to
deserialise with:
```
InvalidDefinitionException: Java 8 date/time type `java.time.LocalDate`
not supported by default: add Module "com.fasterxml.jackson.datatype:jackson-datatype-jsr310"
```
After adding `jackson-datatype-jsr310` to the classpath, the next failure
surfaced:
```
MismatchedInputException: Cannot deserialize value of type
`java.time.LocalDate` from Object value (token `JsonToken.START_OBJECT`)
```

### Root cause
Two problems layered on top of each other:

1. **openapi-generator has a built-in type mapping**: any schema whose
   inferred name is `Date` (regardless of the schema's actual shape) is
   collapsed to `java.time.LocalDate`. WA's shared date schema was in
   `parts/schemas/date.yml`, which — via bundle → PascalCase — became
   `Date` and triggered the mapping. All 146 uses of `updateDate`
   inherited `LocalDate`, ignoring WA's actual `{date, timezone,
   timezone_type}` PHP DateTime envelope shape.
2. **WA's `date` field is NOT ISO-8601**. Even after forcing the
   envelope model, `date: type: string, format: date-time` mapped to
   `OffsetDateTime`, which rejected WA's literal `'YYYY-MM-DD
   HH:MM:SS.000000'` (space separator, microseconds, no offset).

### Local fix
1. `git mv parts/schemas/date.yml parts/schemas/date-envelope.yml`.
2. Updated all 67 refs across `parts/**/*.yml`.
3. Added `title: WaDateEnvelope` inside the schema — this is what
   actually neutralises the generator's built-in mapping. Renaming the
   file alone was not sufficient; the generator was still normalising
   the schema name to `Date` until a `title` was declared.
4. Dropped `format: date-time` from the `date` string property, leaving
   it as a plain `string` with a comment describing WA's PHP
   `'Y-m-d H:i:s.u'` format.
5. Corrected `timezone_type` from `type: number` → `type: integer,
   format: int32` (WA returns the literal integer `3`, not a float).

Consumers of a generated client will also need to add
`com.fasterxml.jackson.datatype:jackson-datatype-jsr310` (or the
Boot-managed `spring-boot-starter-json`) to their classpath so their
Jackson `ObjectMapper` can handle Java 8 date types. Not a spec issue,
but a footgun worth noting.

### Recommendation
- Rename the WA schema at source — any of `WaDate` / `DateEnvelope` /
  `DatetimeWrapper` / `WaDateEnvelope` would work. `Date` collides with
  a widely-used code generator default.
- Independently, drop the `format: date-time` claim on the inner `date`
  property (or change the server to emit ISO-8601). The current
  declaration is misleading — WA's payload is *not* ISO-8601.

### Correction (follow-up sweep)
The original Discovery 10 claim of "updated all 67 refs" was wrong. A
follow-up sweep found **6 stale refs to the removed `date.yml` file** in:

| File | Line |
|---|---|
| `parts/schemas/prompt.yml` | 56 |
| `parts/schemas/character.ref.yml` | 43 |
| `parts/schemas/campaign.ref.yml` | 45 |
| `parts/schemas/base.yml` | 42 |
| `parts/schemas/customarticletemplate.ref.yml` | 48 |
| `parts/schemas/orgchart.yml` | 56 |

All 6 live inside `parts/schemas/` and referenced their neighbour via a
**bare filename** (`$ref: 'date.yml'`) instead of a relative path
(`$ref: '../schemas/date.yml'`). The initial rename pass only caught the
relative-path form. Symptom was 22 `Error obtaining the datatype from
ref: ./parts/schemas/date.yml` warnings from the generator, plus the six
affected schemas silently fell back to `object`-typed `updateDate`
fields.

Note for future spec-rename operations: audit both relative-path AND
bare-filename ref forms.

Fix: bulk `sed` replacement of `'date.yml'` → `'date-envelope.yml'`
across the six files; regeneration now emits zero stale-date-ref errors.

---

## Discovery 11 — Systematic spelling sweep (10 description-level typos + 3 unverified property-name misspellings)

### Symptom
A spelling audit found 13 typos across the patched spec. Discovered via
`codespell` (with expanded `clear,rare,informal,code` dictionaries) plus
targeted greps for known WA-specific misspellings (`manuscipt` and
similar).

### Description-level typos (10, all fixed locally — zero deserialization risk)
| File | Line | Typo | Correction |
|---|---|---|---|
| `parts/category/schemas/category.yml` | 4 | `identifing` | `identifying` |
| `parts/image/schemas/image.yml` | 4 | `identifing` | `identifying` |
| `parts/image/schemas/image.yml` | 53 | `identifing` | `identifying` |
| `parts/image/schemas/image.yml` | 105 | `Webiste` | `Website` |
| `parts/blocktemplate/schemas/blocktemplate.yml` | 4 | `identifing` | `identifying` |
| `parts/blocktemplate/schemas/blocktemplatepart.yml` | 4 | `identifing` | `identifying` |
| `parts/blocktemplate/schemas/blocktemplatepart.yml` | 60 | `identifing` | `identifying` |
| `parts/block/schemas/block.yml` | 4 | `Metdata` | `Metadata` |
| `parts/manuscript/manuscript.yml` | 33 | `manuscipt` | `manuscript` |
| `parts/responses/BadRequest.yml` | 3 | `unparseable` | `unparsable` |

The `BadRequest.yml` entry is a fork-authored replacement file (the
upstream original was unavailable via the CDN when the fork was first
built); correcting it is uncontroversial. The other 9 are all in
WA-authored schemas.

### Property-name misspellings (3, pending live probe)
| File | Line | Suspicious property | Correct? |
|---|---|---|---|
| `parts/image/schemas/image.yml` | 146 | `charater:` (in `ImageRef`) | Likely `character` |
| `parts/image/schemas/image.yml` | 148 | `gallieries:` (in `ImageRef`) | Likely `galleries` |
| `parts/image/schemas/image.yml` | 173 | `charater:` (in `ImageUpdate`) | Likely `character` |

Property names are load-bearing — fixing them locally without verification
risks breaking deserialization if WA's actual JSON still emits the typos.
`pywaclient` has no `image` test data and does not reference either
spelling in its Python source, so it cannot act as an oracle.

### Local fix
Applied all 10 description-level fixes via bundled edits. Property-name
items intentionally deferred until a live probe of `GET /image?id=<real>`
resolves them.

### Recommendation
- Batch-correct all 10 description-level typos in a single upstream
  change — low-effort win.
- For the 3 property-name misspellings: resolve via live probe when
  possible. If WA's JSON emits `charater`, this is a server-side typo
  that WA should prioritise (breaks every generated client if fixed
  silently later). If WA's JSON emits `character`, this is a
  spec-side typo — the spec can be corrected independently of server
  code.

### Update (post-probe attempt)
Live probe attempts were **blocked by a WA server-side regression on
image endpoints**. This finding is escalated to a standalone entry —
see Discovery 12. At the time, this fork preserved the misspelled keys
`charater` and `gallieries`.

### Update (2026-12-02)
Resolved by Discovery 13. The live keys are `character` and `galleries`.
This fork uses those names.

---

## Discovery 12 — `/image` and `POST /world/images` return HTTP 500 with HTML branded error page (blocks image endpoint verification)

### Symptom
Every call to WA's image endpoints returns 500 with the standard
Cloudflare/WA HTML error page, regardless of granularity or world.
Reproduced against two different worlds owned by the same
Grandmaster-tier account. Other endpoints (`/identity`, `/world`,
`/user/worlds`, `/article`) continue to return 200 with the same
credentials in the same session, so this is not an auth or account
issue.

### Reproducer
| Probe | HTTP |
|---|---|
| `GET /identity` (control) | 200 |
| `GET /image?id=<int>` | **500** |
| `GET /image?id=<int>&granularity=-1` (pywaclient default) | **500** |
| `GET /image/<int>` (path-segment; sanity) | 404 |
| `POST /world/images?id=<world>` body `{limit:50,offset:0}` | **500** |
| `POST /world/images?id=<second-world>` body `{limit:50,offset:0}` | **500** |
| `GET /world?id=<world>&granularity=2` (control) | 200 |

Cover object inside the world response confirms Image entities are still
referenced elsewhere in the API (`cover.entityClass = "Image"`,
`cover.id = -1`), so the schema itself is live — the two dedicated
image endpoints are what's broken.

### Impact
- Blocks empirical resolution of the `charater` / `gallieries`
  property-name typos flagged in Discovery 11.
- Prevents client consumers from listing or reading any image metadata
  at all — every `ImageApiClient.readImage(...)` and
  `WorldApiClient.readWorldImages(...)` call currently fails.
- Not caused by this fork's patches: the request shape matches
  pywaclient's contract exactly.

### Local action
None possible — this is a WA server-side issue. Property-name typos in
`image.yml` are intentionally left as-is until either (a) WA's endpoints
recover and the real JSON can be probed, or (b) WA confirms upstream that
their canonical shape uses `character`/`galleries`.

### Ancillary CDN findings
The WA UI does successfully serve image bytes — the metadata endpoint is
the failing layer. From a user-visible URL in the WA UI:

```
https://wa-cdn.nyc3.digitaloceanspaces.com/user-data/production/<user-uuid>/uploads/images/<md5-hex>.<ext>
```

Direct `curl` (no WA auth headers) against this URL returns `HTTP/2 200`
with `content-type: image/png` and correct content-length. Confirms:

- `/image?id=...` is **metadata-only** by design (matches pywaclient's
  two-step `get_binary` → `metadata['url']` → `download_binary(url)`).
- Bytes are served publicly from DigitalOcean Spaces via two hostnames:
  - `wa-cdn.nyc3.digitaloceanspaces.com` — direct object store, used for
    user uploads under `user-data/production/<user-uuid>/uploads/images/`.
  - `wa-cdn.nyc3.cdn.digitaloceanspaces.com` — DO-CDN-fronted alias,
    used for platform defaults like `assets/prod/prodromos-client/images/`
    (observed as `world.cover.url` on unsetcover worlds).
- Filenames appear to be MD5 content hashes (32 hex chars). Likely
  content-addressed storage.

Spec inaccuracy noted: `parts/image/schemas/image.yml:33` declares
`url:` with example
`"https://www.worldanvil.com/uploads/images/<image-id>.<image-extension>"`
— that domain and path pattern do not match either observed CDN URL
shape. Cosmetic (doesn't affect client behavior) but worth including
upstream so WA can update the example. **Not** patched locally: only
one probe point, and the example may be intentionally generic across
worlds that weren't sampled.

### Recommendation
1. **Restore `/image` and `POST /world/images`.** They return 500 with
   HTML body across multiple worlds and granularities. This is
   server-side; no client-side workaround possible. P0.
2. **`charater` / `gallieries` property-name resolution is blocked on
   #1.** Once WA's image endpoints are healthy, re-probe `GET /image?id=<real>`
   and determine whether these are server-side or spec-side typos. File
   the appropriate corrective fix at that point.
3. **`url` example inaccuracy** (see Ancillary CDN findings above). Low
   severity; bundle with description-typo batch from Discovery 11.

Items 1 and 2 were resolved on 2026-12-02. See Discovery 13.

---

## Non-blocking observations

These do not prevent generation but affect the shape of the resulting
client. Logged for reference so they can be prioritised alongside the
main discoveries above.

- **`Undefined array inner type for null`** ERROR-level messages (7+
  occurrences during validate; more during generate). These come from
  schemas that declare `type: array` without an `items:` block. The
  generator falls back to `List<String>`, which is almost always wrong. A
  separate discovery pass could enumerate every offending property and
  add `items:` (usually `type: object` with an `id`/`title` pair, based
  on WA's ref-shape convention).
- **`allOf schema 'null' containing multiple types (not model) is not
  supported at the moment`** WARN-level messages from
  `InlineModelResolver`. These indicate composed schemas where the
  generator cannot cleanly reduce to a single model type; usually harmless
  but worth cataloguing.
- **`Validation 'minimum' has no effect on schema 'string'. Ignoring!`** —
  the published `limit.yml` uses `type: string` with `minimum`/`maximum`.
  This fork types both fields as `integer` (see
  [UPSTREAM_ISSUES.md](./UPSTREAM_ISSUES.md) § P3.5).

---

## Discovery 13 — December 2026 live pass

### Symptom
The July catalog left image keys unresolved, left several live routes
out of the spec, and left request bodies empty where the server accepts
a body. A later pass checked the spec against the test world.

### What the live API did
- Image metadata reads and the world image list return 200. `PUT /image`
  creates a record when `filename`, `state`, `isFeatured`, and `data` are
  sent. Granularity 2 and 3 return `character` and `galleries`, not
  `charater` or `gallieries`. Image `7812044` is in gallery `220862`
  ("Test Gallery 1"). There is no public `/gallery` route.
- Era paths still return HTML 404. Timeline reads at granularity 2 and 3
  return era references only. `PATCH /timeline` with `eras` returns HTML
  500. `PUT /timeline` ignores an `eras` array.
- `PUT /history` requires `title`, `year`, and `world: {id}`.
- Interactive-table `options`, `columns`, and `rows` round-trip. An empty
  payload object is returned as `[]`. The files shared by jedi_trem were
  checked claim by claim. Claims that `payload` is required, and that it
  must be a string, were rejected by the API.
- `POST /world/blocks` and `POST /map/markers` return 403
  `access_denied`. `POST /blocktemplate/blocktemplateparts` returns 422.
  `PUT`, `PATCH`, and `DELETE` on `/rpgsystem` were not exercised against
  an owned system.

### Local fix
The spec in this repo was updated to match the calls that succeeded.
Keys the live API did not return were removed or renamed. Fields that
return HTML 500, or that return 200 and do not persist, are described
on the schema. Granularity responses that overlap use `anyOf`.
Manuscript operations declare the shared 4xx responses. `redocly lint`
reports 0 errors and 0 warnings.

### Recommendation
Restore a public way to create and edit eras, or document them as
read-only references. A PATCH that cannot be stored should return a
JSON error instead of an HTML 500. The 403s on `/world/blocks` and
`/map/markers` are access denials on routes that exist, so the list
shape is still unknown.
