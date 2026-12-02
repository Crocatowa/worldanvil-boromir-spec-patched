# Upstream Issues Addressed by This Fork

This document catalogs the issues in the upstream World Anvil (Boromir) OpenAPI 3.0.3 specification and API runtime that this fork addresses (or documents when a local fix isn't possible). Each item lists root cause, current runtime evidence, whether this fork patches the issue, and a recommended fix at source.

The intent is **descriptive**, not prescriptive: this is what the fork sees and what it does about it. World Anvil has separately acknowledged an ongoing API overhaul; individual items here may be resolved by that overhaul. Consult upstream directly for status.

The catalog below is the July 2026 baseline. The December 2026 section states what a later live pass changed. Items not mentioned there were not re-tested.

## December 2026 status

Live checks against the same test world, through 2026-12-02. `redocly lint` on this revision reports 0 errors and 0 warnings. `openapi-generator validate` reports no validation issues.

**No longer reproducing**

- **P0.1.** `GET /image?id=7812044` and `POST /world/images` return 200. `PUT /image` creates a metadata record when `filename`, `state`, `isFeatured`, and `data` are sent. The earlier HTML 500 did not recur.
- **P5.1.** The live keys are `character` and `galleries`. This fork uses those names. Image `7812044` is in gallery `220862` ("Test Gallery 1"). There is still no public `/gallery` route (`GET` and `OPTIONS` return HTML 404).
- **P3.7.** The examples `redocly` flagged were corrected. The warning count is 0.

**Already patched in this fork, upstream status unknown**

- **P3.5.** `parts/schemas/limit.yml` in this fork types `limit` and `offset` as `integer`. List calls accepted integers.
- **P1.7.** `chronicle.update.yml` in this fork is a real update body. A live PATCH stored `title`, `state`, and `description`. `folderId` returned 200 and persistence was not confirmed. `slug` returns HTML 500.
- Granularity responses that overlap are `anyOf`, not `oneOf`. Manuscript operations declare the shared 400, 401, 403, 404, 405, and 422 responses.

**Routes added after a live check**

Board, board post, campaign, interactive table, org chart, generator, router, template, custom article template, and user-level notebook, generator, router, and template lists. Chronicle read and update shapes were rewritten from captures. `PUT /history` requires `title`, `year`, and `world: {id}`. `GET /variable` has a read schema. Manuscript child reads have schemas.

**Still open**

- **P4.4.** No public era route. A timeline read at granularity 2 and 3 returns era references only. `PATCH /timeline` with `eras` returns HTML 500. `PUT /timeline` accepts an `eras` array and then reads `eras` back as null.
- `POST /world/blocks` and `POST /map/markers` return JSON 403 `access_denied` for this account. The routes exist.
- `POST /blocktemplate/blocktemplateparts` returns 422 with a Doctrine error (`no field named name` on the Block entity).
- `POST /markertypes` did not return a world-scoped marker type created in the test world. A full scan of 616 entities had `world: null` on every row.
- `PUT`, `PATCH`, and `DELETE` on `/rpgsystem` are unverified. A nil id returns HTML 500. The shared catalog entry was not written. Creating a custom RPG system is a World Anvil request, not a test-world create.
- Standalone campaign child routes (`/session`, `/party`, `/logentry`, `/character`) return HTML 404. The campaign read includes those children as references at granularity 2 and 3.
- Some 422 bodies include a server stack trace. Paths from those traces are not copied here.
- Some PATCH fields return 200 and do not persist. The schema descriptions record the ones that were checked. That list is not every field in the spec.

## References and credits

These sources were leads. Nothing from them is copied into this repo. A route or field is in the spec only after a live check.

- [SoulLink](https://gitlab.com/SoulLink), with explicit permission to consult and cross-reference: [pywaclient](https://gitlab.com/SoulLink/world-anvil-api-client) (Apache 2.0) and [world-anvil-kotlin-api-client](https://gitlab.com/SoulLink/world-anvil-kotlin-api-client).
- [Tillerz](https://github.com/Tillerz), [wa-tools](https://github.com/Tillerz/wa-tools). A World Anvil backup tool. It was the lead for the campaign, interactive table, org chart, and calendar routes. Those routes were then checked live. Its README also names campaign child routes that return HTML 404.
- jedi_trem (Discord) shared `interactive-table.openapi.yml` and `interactive-table.schema.json`. Each claim was checked live. The payload's `options`, `columns`, and `rows` round-trip. Claims that `payload` is required and that it must be a string were rejected by the API and are not in this spec.

---

## Overview

**Method used to produce this catalog:**

1. Fork the upstream spec locally; run strict OpenAPI 3.0.3 validation via `redocly lint` and `openapi-generator validate`.
2. For each validation failure or shape ambiguity, run live probes against the API to observe what the runtime actually emits.
3. Attempt code generation via `openapi-generator kotlin-spring --library=spring-cloud --additional-properties=useSpringBoot3=true` (a Kotlin Feign client on Spring Boot 3). Patch spec issues that block generation.
4. Run end-to-end smoke tests against the live API using the generated client.

**Evidence quality**: Every runtime item in this catalog is grounded in captured request/response evidence against a Grandmaster-tier account, restricted to a dedicated Test World with no real content. Spec-file references point at the upstream `openapi.yml` bundle structure.

**Priority tiers used below:**

| Tier | Meaning |
|---|---|
| **P0** | Service-affecting: blocks core client functionality against the live API |
| **P1** | Spec bugs that block automated code generation |
| **P2** | Runtime response-shape bugs that produce incorrect or unexpected client behaviour |
| **P3** | Schema-quality issues (type/format confusion, validator warnings, cosmetic) |
| **P4** | Missing or stale endpoints and schemas |
| **P5** | Findings originally blocked on the `/image` outage. That outage did not reproduce in December 2026. |

Executive summary of the highest-leverage items follows below; full per-item detail follows that.

---

## Executive summary — five items with highest impact per unit of fix effort

If the WA API team can only address a handful of items, these five deliver the largest quality-of-life improvement for third-party clients.

1. **P0.1 — `/image` and `POST /world/images` return HTTP 500.** Blocks all image metadata reads for every client. Server-side; no client-side workaround possible. As of 2026-12-02 these calls return 200. See the December 2026 status.
2. **P1.10 — `Date` schema name collides with `openapi-generator`'s built-in `LocalDate` mapping.** Every downstream `updateDate` field deserialises wrong for any client generated via the Kotlin, Java, or C# generators until this is renamed. A one-word rename in the spec fixes it globally.
3. **P3.5 — `parts/schemas/limit.yml` declares `limit`/`offset` as `type: string` with numeric `minimum`/`maximum`.** The shape is broken at source. Every list endpoint (`General`, `Articles`) is affected. One-word fix (`string` → `integer`).
4. **P1.7 — `parts/timeline/schemas/chronicle.update.yml` is served as a 0-byte file on the CDN.** Blocks Chronicle `PATCH` validation. Every consumer has to author a local stub.
5. **P2.6 — Runtime 422 shape and published `UnprocessableEntity` schema don't match each other or the 401/404 envelope shape.** Empirical 422 emits `{success: false, error: "<human sentence>", trace: null}`; the published schema declares `{success, status, error: {summary, traceStack}}`; 401 and 404 use yet a third shape. Unifying these would remove per-status special-casing from every strict client.

Everything else in this catalog is genuine but lower-leverage — either narrower in blast radius, or already worked around locally, or purely cosmetic.

---

## P0 — Service-affecting

### P0.1 — `/image` and `POST /world/images` return HTTP 500 with HTML error page

**Symptom**: Both endpoints return HTTP 500 with the branded WA HTML error page across multiple worlds owned by the same Grandmaster-tier account. `GET /identity`, `GET /world`, `GET /article`, and `POST /user/worlds` all return 200 in the same session with the same credentials, so this is not an auth or account issue.

**Evidence**:

| Probe | Result |
|---|---|
| `GET /identity` (control) | 200 |
| `GET /world?id=<world>&granularity=2` (control) | 200 |
| `GET /image?id=<int>` | **500** |
| `GET /image?id=<int>&granularity=-1` (pywaclient default form) | **500** |
| `POST /world/images?id=<world>` with body `{limit:50,offset:0}` | **500** |

Reproduced against a second world with the same result. `pywaclient` uses identical request shapes; not a spec-side issue.

**Impact**: All image metadata operations fail. Image bytes remain accessible via the DigitalOcean Spaces CDN URLs embedded in world/article responses, but listing images by world and fetching image metadata by ID are entirely blocked.

**Fork patch**: None possible while the 500 stood. As of 2026-12-02, `GET /image` and `POST /world/images` return 200, and `PUT /image` creates a metadata record. The image read and create schemas in this fork match those calls.

**Recommendation**: Restore metadata endpoints.

---

## P1 — Spec bugs blocking automated codegen

### P1.1 — Missing `allOf:` wrapper on four schemas in `parts/blocktemplate/schemas/blocktemplate.yml`

**Symptom**: `openapi-generator validate` fails with `java.lang.ClassCastException: ArrayNode cannot be cast to ObjectNode` before any codegen work runs. `redocly` accepts the broken shape silently.

**Root cause**: `BlockTemplateExtended`, `BlockTemplateFull`, `BlockTemplateUpdate`, and `BlockTemplateCreate` are declared as raw YAML sequences:

```yaml
BlockTemplateExtended:
  - $ref: '#/BlockTemplate'
  - type: object
    ...
```

Under OpenAPI 3.0.3, a schema value must be a JSON object; the array must sit under a composition keyword (`allOf`, `oneOf`, `anyOf`). The correct pattern is used elsewhere in the same file (`BlockTemplateReturnRef`, `BlockTemplate`), so this appears to be an authoring inconsistency, not an intentional shape.

**Fork patch**: Added the missing `allOf:` header (and shifted array-entry indentation by +2 spaces) for all four schemas.

**Recommendation**: Correct at source. Grep the spec for sibling occurrences — see P1.2 for one that turned up.

### P1.2 — Same `allOf:` bug in `parts/variable/schemas/variablecollection.yml`

**Symptom**: Same `ClassCastException`, surfaced after P1.1 was fixed.

**Root cause**: `VariableCollectionCreate` has an outer array wrapper containing an `allOf`:

```yaml
VariableCollectionCreate:
  - allOf:
      - $ref: '#/VariableCollectionUpdate'
      - type: object
        ...
```

The outer array is invalid; the `allOf` should be the direct value.

**Fork patch**: Removed the outer array wrapper.

**Recommendation**: Group with P1.1 as the same class of bug. Two independent occurrences suggest a common authoring/export mistake — worth reviewing the pipeline that produced them.

### P1.3 — Broken nested-`properties` structure in `parts/timeline/schemas/history.category.schema.yml`

**Symptom**: Jackson deserialisation error from `openapi-generator validate`; parser cannot map the structure to `Map<String, Schema>`.

**Root cause**: An errant nested `type: object` and inner `properties:` were interleaved between the outer `properties:` and the actual field definitions:

```yaml
type: object
title: History Category Schema
properties:
    type: object      # <-- errant
    properties:       # <-- errant
      id: ...
```

**Fork patch**: Removed the errant lines and re-indented actual field definitions.

**Recommendation**: Looks like a one-off editing accident. Correct at source.

### P1.4 — Postman/Insomnia export artifacts across 11 files

**Symptom**: `openapi-generator generate` crashes with a `titleCase("")` NullPointerException on multiple `create*` operations. `redocly` accepts the broken files silently.

**Root cause**: The same block appears identically across 11 files, strongly suggesting it was pasted from an unsanitised Postman/Insomnia export:

```yaml
parameters:
  - name: ''
    in: query
    schema:
      type: string
      example: ''
requestBody:
  ...
```

The empty-string `name:` is what crashes the generator's model-name synthesis. Additionally, `parts/timeline/chronicle.yml` had:
- Per-operation duplicate auth headers (`x-application-key`, `x-auth-token`) that belong in `components.securitySchemes`
- Missing response schemas on `readChronicle` / `createChronicle` (`'200':` blocks with description but no `content:` / `schema:`)
- Postman template literals in `example:` fields: `'{{worldId}}'`, `'{{x-application-key}}'`

**Affected files**:
- `parts/timeline/chronicle.yml`
- `parts/manuscript/manuscript.yml`
- `parts/manuscript/manuscript-{beat,bookmark,label,part,plot,stat,tag,version}.yml` (8 files)
- `parts/variable/variable.yml`

**Fork patch**: Removed the bogus `parameters:` block from all 11 files. Rewrote the two chronicle operations to add proper response schemas and drop the duplicated auth headers.

**Recommendation**: Sanitise the export pipeline (or manual authoring step) that produced these. The identical shape across 11 files should be greppable in the source of truth.

### P1.5 — `parts/responses/*.yml`: partial or missing shapes published

**Current state**: The six `parts/responses/{BadRequest, Unauthorized, Forbidden, NotFound, MethodNotAllowed, UnprocessableEntity}.yml` files vary in completeness. Two are description-only (no `content:` block, no schema) and one has a schema shape that doesn't match the runtime response (see P2.6):

| File | State | Comment |
|---|---|---|
| `BadRequest.yml` | Description-only, no schema | Same shape as MethodNotAllowed. Empirically unreachable (see P2.5), so shape absence may be intentional. |
| `Unauthorized.yml` | Full schema: `{success, error}` with `default: 'access_denied_auth_failed'` | Matches empirical shape (envelope keys correct; `trace: null` observed empirically but absent from schema). |
| `Forbidden.yml` | Full schema: `{success, error}` with `default: 'access_denied'` | Empirically unreachable (see P2.5). |
| `NotFound.yml` | Full schema: `{success, error}` with `default: 'resource_not_found'` | Matches empirical DELETE-404 shape. Note: GET-404 returns `success: "false"` as a *string* — see P2.3. |
| `MethodNotAllowed.yml` | Description-only, no schema | Description explicitly notes "The response is an HTML page" — acknowledges P2.4 at the spec level. |
| `UnprocessableEntity.yml` | Full schema: `{success, status, error: {summary, traceStack}}` | **Does not match runtime response.** See P2.6. |

Additionally, CDN access to these files has historically been intermittent: some files have at various times returned HTTP 403, requiring local inlining.

**Fork patch**: Local stubs match the shapes now published for 401/403/404. The bundle references upstream `parts/responses/*.yml` paths; local stubs are used as fallbacks where upstream shapes are absent or mismatched.

**Recommendation**:
- (a) Add `content:` blocks with schema refs to `BadRequest.yml` and `MethodNotAllowed.yml`, or note in the schema description that these responses intentionally have no JSON body.
- (b) Correct the `UnprocessableEntity.yml` schema to match runtime — see P2.6 for full details.
- (c) Investigate the CDN issue that caused historical 403s so it doesn't recur.

### P1.6 — `parts/schemas/limit.yml` — CDN access historically intermittent

**Symptom**: The file has at times returned HTTP 403 from the CDN, blocking any consumer that couldn't inline it locally.

**Current state**: Content served correctly. However, inspection confirms the `type: string` numeric-bounds bug — see P3.5.

**Recommendation**: Investigate the CDN pattern that produces intermittent 403s so it doesn't recur. Independently, fix the `type: string` bug (P3.5).

### P1.7 — `parts/timeline/schemas/chronicle.update.yml` served as 0-byte file on CDN

**Symptom**: HTTP 200 with `content-length: 0` on the CDN. Blocks Chronicle `PATCH` validation without local intervention.

**Fork patch**: Authored a permissive stub locally (`additionalProperties: true`) to unblock validation. Not a substitute for the real schema.

**Recommendation**: Restore the file content on the CDN. Whatever pipeline stage produces the intermittent 403s (see P1.5, P1.6) may share a root cause with this file's 0-byte serving.

### P1.8 — Response-code indentation bugs in `parts/article/article.yml` and `parts/notebook/notebook-notesections.yml`

**Symptom**: 31 `redocly` structural errors before local fix.

**Root cause**:
- In `article.yml` (all 4 verbs): response-code keys (`'400':` through `'422':`) are indented at the same level as `responses:`, so YAML parses them as siblings of `responses:` rather than nested children. 24 errors across 4 verbs.
- In `notebook-notesections.yml`: the `responses:` header line itself is missing entirely, so the `'200':`–`'422':` blocks are parsed as direct children of `requestBody:`. 7 errors.

**Fork patch**: Bumped `'400':`–`'422':` indentation by +2 in `article.yml`; inserted the missing `responses:` line in `notebook-notesections.yml`.

**Recommendation**: Correct at source. Retired 31 `redocly` errors with these two changes alone.

### P1.9 — Security scheme names contain spaces

**Symptom**: Every security scheme name in `components.securitySchemes` fails the OpenAPI 3.0.3 identifier regex `^[a-zA-Z0-9._-]+$`. Some generators reject the spec outright; others emit garbled configuration class names.

**Root cause**: `components.securitySchemes` uses keys like `Application Key` and `User Authentication Token` (with spaces).

**Fork patch**: Renamed to `ApplicationKey` and `UserAuthenticationToken` (PascalCase) with references updated in every parts file.

**Recommendation**: Correct at source with the same PascalCase renames.

### P1.10 — `Date` schema name collides with `openapi-generator`'s built-in `LocalDate` mapping

**Symptom**: Every model containing an `updateDate` field fails to deserialise in smoke tests with `MismatchedInputException: Cannot deserialize value of type java.time.LocalDate from Object value`.

**Root cause**: `openapi-generator` has a hard-coded type mapping: any schema whose inferred name is `Date` — regardless of the schema's actual shape — is collapsed to `java.time.LocalDate`. WA's shared date envelope schema lives in `parts/schemas/date.yml`, which via bundle → PascalCase becomes `Date` and triggers this mapping. All ~150 uses of `updateDate` across the spec inherit `LocalDate`, ignoring WA's actual `{date, timezone, timezone_type}` envelope shape.

**Fork patch**: Renamed the schema file to `date-envelope.yml`, added `title: WaDateEnvelope` inside the schema (the `title:` is what actually neutralises the generator's built-in mapping — the file rename alone is insufficient), and updated 73 downstream `$ref` paths.

**Recommendation**: Rename the schema in the source spec. Any of `WaDate`, `DateEnvelope`, `DatetimeWrapper`, `WaDateEnvelope` would work; the point is only that `Date` is a name almost every mainstream generator specifically hooks. This is arguably the single-highest-leverage fix in the catalog (see executive summary).

---

## P2 — Runtime response-shape bugs

### P2.1 — `date` property emits PHP `'Y-m-d H:i:s.u'` format, not ISO-8601

**Symptom**: After resolving P1.10, `updateDate.date` still fails to deserialise as `OffsetDateTime` (which is what `openapi-generator` emits for `type: string, format: date-time`). Observed literal value: `'2024-XX-XX HH:MM:SS.000000'` — space separator (not `T`), microseconds, no timezone offset.

**Root cause**: The spec declares `format: date-time` (implying ISO-8601), but the WA backend emits PHP's `DateTime::format('Y-m-d H:i:s.u')`.

**Fork patch**: Dropped `format: date-time` from the inner `date` property; left it as a plain `string` with a description documenting WA's actual format. Downstream clients now handle the field as a string and parse if needed.

**Recommendation**: Either change server output to ISO-8601 (`date.toISOString()` equivalent), or update the spec to remove the `format: date-time` claim so client generators don't produce broken parsers.

### P2.2 — `updateDate` is empirically nullable on freshly-created entities, but `$ref` cannot compose with `nullable`

**Symptom**: `updateDate: null` observed on freshly-created folders and calendars during create-then-read probes. OpenAPI 3.0.3 does not permit `$ref` to compose cleanly with `nullable: true` — client generators either accept the `$ref` and reject `null` at runtime, or accept `null` and lose the type.

**Fork patch**: Documented in schema descriptions; no structural change (there is no clean structural fix under OpenAPI 3.0.3).

**Recommendation**: Either always return a date envelope for `updateDate` (mirroring `creationDate`, perhaps duplicating the creation timestamp until an actual update happens), or acknowledge that consumers must tolerate `null` at every `updateDate` site.

### P2.3 — 404 responses: `success` value is `"false"` (string) on GET but `false` (boolean) on DELETE

**Symptom**: Same status code, same JSON envelope shape, but the `success` field's JSON type varies by handler. `GET /article?id=<bogus>` returns `{"success":"false","error":"resource_not_found","trace":null}` (string). `DELETE /article?id=<bogus>` returns `{"success":false,"error":"resource_not_found","trace":null}` (boolean).

**Recommendation**: Standardise on boolean `false`. String values would satisfy strict JSON but not strict typing.

### P2.4 — 405 responses return `text/html` (branded 404 page) instead of `application/json`

**Symptom**: Sending an unsupported verb (e.g. `PATCH /identity`) returns the WA-branded HTML 404 page with `Content-Type: text/html`, not the JSON error envelope declared in the spec's `MethodNotAllowed` response.

**Recommendation**: Return `application/json` matching the declared error envelope. Strict clients (including the Feign client that this fork generates) fail hard on the content-type mismatch.

### P2.5 — Declared `400` and `403` refs across every endpoint are unreachable in practice

**Symptom**: Every endpoint declares `'400':` and `'403':` response refs, but live error probing could not induce either from any endpoint. WA silently coerces invalid input to defaults and collapses auth failures to 401.

**Recommendation**: Either remove the refs from endpoints that never emit these codes, or document them explicitly as aspirational.

### P2.6 — 422 shape: runtime, published schema, and 401/404 shape all differ from each other

**Three separate shapes are in play, none of which agree:**

**Empirical runtime shape** (observed via `PUT /folder` / `PUT /calendar` with missing `world.id`):

```json
{"success": false, "error": "No World Id Provided", "trace": null}
```

**Published schema shape** (`parts/responses/UnprocessableEntity.yml`):

```yaml
type: object
properties:
  success: { type: boolean, default: false }
  status:  { type: string,  default: 'Unprocessable Data provided' }
  error:
    type: object
    properties:
      summary:    { type: string }
      traceStack: { type: string }
```

**Shape of 401 and 404 published schemas**:

```yaml
type: object
properties:
  success: { type: boolean, default: false }
  error:   { type: string,  default: '<machine code>' }
```

Note how `success` is a boolean in all three, but the field structure diverges after that: 401/404 have `error: <flat machine code>`; 422's published schema has `error: <nested object>` and adds a `status:` field; 422's *runtime* response has `error: <flat human sentence>` and a `trace: null` field.

**Recommendation**: Pick one shape and unify. A useful shape would be `{success, error, message, trace?}` where `error` is a machine-readable code (`access_denied`, `resource_not_found`, `validation_failed`, etc.) and `message` is a human-readable string that clients can surface. Machine-readable codes let clients build reliable error handling; free-form strings force string-matching against localisation-fragile values. The runtime response for 422 must also be updated to match whatever shape lands.

### P2.7 — `PUT /calendar` returns `folderId` as integer; `PATCH`/`GET` return same field as string

**Symptom**: Same entity, same field, different JSON types depending on the verb that returned the response. Observed values: `PUT` → `-1` (integer); `PATCH`/`GET` → `"-1"` (string).

**Recommendation**: Pick one representation and unify across verbs. String across the board would be safer (numeric IDs eventually collide with UUIDs elsewhere in WA's model).

### P2.8 — `POST /world/folders` silently coerces invalid `entityType` filters

**Symptom**: Sending an obviously-invalid `entityType` filter (probed with `"BOGUS_TYPE_XYZ"`) returns `200 {success: true, entities: []}` — indistinguishable from a valid-but-empty result.

**Recommendation**: Return 422 for unknown filter values. Silent coercion makes it impossible for clients to distinguish "no matching data" from "typo in filter code."

### P2.9 — `POST /world/folders` requires `entityType` in body but this is undocumented

**Symptom**: Omitting `entityType` from the request body returns an empty result regardless of the world's populated data. The endpoint description does not mention this requirement.

**Recommendation**: Document the required filter in the endpoint description.

---

## P3 — Schema-quality issues

### P3.1–P3.3 — Type / format confusion class (three occurrences)

**Symptom**: Three files use OpenAPI *format* names as *type* names, producing `Any`-typed fields in generated clients. All produce non-fatal generator warnings.

| File | Field | Broken | Should be |
|---|---|---|---|
| `parts/user/schemas/user.two.yml:82` | `User.onboardingProgress` | `type: int32` | `type: integer, format: int32` |
| `parts/block/schemas/block.yml:76` | `Block.dataParser` | `type: yaml` | `type: string, format: yaml` |
| `parts/notebook/schemas/note.create.yml`, `note.update.yml` | `Note.weight` | `type: number, format: int32` | `type: integer, format: int32` |

The correct patterns exist elsewhere in the same files (e.g. `Block.textualdata` two properties below the broken `Block.dataParser`), so these are inconsistencies rather than deliberate.

**Fork patch**: All three patched.

**Recommendation**: Correct at source. Group as a class.

### P3.4 — Mis-indented `format: uuid` in `parts/map/schemas/markergroup.update.yml:18`

**Symptom**: Jackson deserialisation error from `openapi-generator validate`.

**Root cause**: `format: uuid` was written as a sibling of `id:` under `subscribergroups.items.properties`, turning it into a bogus property named `format` with a string value `uuid`. Property values under `properties:` must be schema objects, so the parser rejects the string.

**Fork patch**: Indented `format: uuid` by +2 spaces so it becomes a child of `id:`.

**Recommendation**: Correct at source.

### P3.5 — `parts/schemas/limit.yml` declares `limit`/`offset` as `type: string` with numeric bounds

**Symptom**: `redocly` warns `Validation 'minimum' has no effect on schema 'string'. Ignoring!` on `#/General`, `#/Articles`, and this fork's added `#/Folders` variants. Empirically WA accepts integer JSON for these fields, so the correct type is `integer`.

**Confirmed at source**: The published `limit.yml` (see P1.6) has the following shape:

```yaml
General:
  type: object
  properties:
    limit:
      type: string
      minimum: 1
      maximum: 50
      example: 50
    offset:
      type: string
      minimum: 0
      example: 0
```

This is not a generator emission quirk — it's a bug in the published spec itself. Every list endpoint referencing `#/General` or `#/Articles` inherits it.

**Fork patch**: This fork types both fields as `integer`. List calls accepted integer `limit` and `offset`.

**Recommendation**: Change `type: string` to `type: integer` in the published spec. The numeric bounds already declared (min/max) then apply correctly.

### P3.6 — 5 `nullable-type-sibling` errors (OpenAPI 3.0.3 violations)

**Symptom**: `redocly lint` reports 5 occurrences of `nullable: true` declared without a `type:` sibling, which is invalid under OpenAPI 3.0.3.

**Recommendation**: Add a `type:` sibling to each. Specific file:line locations documented in `spec-patch-notes.md`.

### P3.7 — `no-invalid-schema-examples` warnings from `redocly lint`

**Symptom**: `redocly lint` reports multiple cases where an `example:` value does not conform to its declared schema. Running `redocly lint` locally surfaces the specific file:line locations.

**Fork patch**: Corrected in this fork. As of 2026-12-02, `redocly lint` reports 0 errors and 0 warnings.

**Recommendation**: Correct the example values (or the schemas) so they align.

### P3.8 — `isReadOnly` property misspellings across 3 schema files (27 occurrences total)

**Symptom**: `isReadOnly` is a no-op in every OpenAPI tool — the correct property name is `readOnly`. All 27 occurrences currently have no effect on client generation.

**Distribution**:

| File | Occurrences |
|---|---|
| `parts/schemas/orgchart.yml` | 13 |
| `parts/schemas/prompt.yml` | 12 |
| `parts/schemas/customarticletemplate.ref.yml` | 2 |

**Recommendation**: Rename all 27 to `readOnly`. Kept as a distinct item from the description-typo batch (P3.9) since these are property-name typos that silently no-op.

### P3.9 — Description-level typo batch (10 items across 7 files)

**Symptom**: Cosmetic typos in `description:` and `example:` string values. No runtime impact but they surface in generated documentation and interactive Swagger UIs.

| File | Line | Typo → Correction |
|---|---|---|
| `parts/category/schemas/category.yml` | 4 | `identifing` → `identifying` |
| `parts/image/schemas/image.yml` | 4 | `identifing` → `identifying` |
| `parts/image/schemas/image.yml` | 53 | `identifing` → `identifying` |
| `parts/image/schemas/image.yml` | 105 | `Webiste` → `Website` |
| `parts/blocktemplate/schemas/blocktemplate.yml` | 4 | `identifing` → `identifying` |
| `parts/blocktemplate/schemas/blocktemplatepart.yml` | 4 | `identifing` → `identifying` |
| `parts/blocktemplate/schemas/blocktemplatepart.yml` | 60 | `identifing` → `identifying` |
| `parts/block/schemas/block.yml` | 4 | `Metdata` → `Metadata` |
| `parts/manuscript/manuscript.yml` | 33 | `manuscipt` → `manuscript` |

**Fork patch**: All 10 patched.

**Recommendation**: Batch-correct at source. The `identifing` occurrences (6 of the 10) suggest a copy-paste chain from a single origin file.

### P3.10 — Filename typo: `manuscript-stats-by manuscipt-version.yml`

**Symptom**: A filename in `parts/manuscript/` contains both a space (which itself is unusual) and the same `manuscipt` typo from P3.9.

**Recommendation**: Rename to `manuscript-stats-by-manuscript-version.yml`. Group with the `manuscipt` typo class.

### P3.11 — `parts/image/schemas/image.yml:33` `url` example does not match observed CDN pattern

**Symptom**: The example URL in the spec is `https://www.worldanvil.com/uploads/images/<image-id>.<image-extension>`. The actual pattern observed via the WA UI is `https://wa-cdn.nyc3.digitaloceanspaces.com/user-data/production/<user-uuid>/uploads/images/<md5-hex>.<ext>` — a public DigitalOcean Spaces CDN URL with a content-hash filename.

**Fork patch**: Not patched (single data point; example may be intentionally generic).

**Recommendation**: Update the example to match the observed CDN URL structure, or add a note explaining the abstraction.

### P3.12 — `type: array` without `items:` block (23+ occurrences)

**Symptom**: `openapi-generator generate` emits 23 `Undefined array inner type for null. Default to String.` warnings during generation. Each corresponds to a schema declaring `type: array` without an accompanying `items:` block. Client generators fall back to `List<String>`, which is almost always wrong.

**Recommendation**: Add an `items:` block to every `type: array`. Running the generator locally surfaces specific file:line locations.

---

## P4 — Missing or stale endpoints and schemas

### P4.1 — `/chronicle` and `/world/chronicles` are commented out in the published spec despite being live

**Symptom**: Direct probes confirm both endpoints work with a Grandmaster-tier account. The `chronicle` tag block in `openapi.yml` was commented out at the time of forking.

**Fork patch**: Uncommented the tag and wired the paths back in based on the (non-empty) `chronicle.yml` files.

**Recommendation**: Uncomment in the canonical spec.

### P4.2 — `/folder` and `/world/folders` are missing from the spec

**Symptom**: Both endpoints are referenced by `pywaclient` and confirmed live via probes, but do not appear in the published spec.

**Fork patch**: Authored spec definitions locally based on probe evidence and pywaclient's contract.

**Recommendation**: Add to the canonical spec. The fork's authored draft is available in-tree as a starting point.

### P4.3 — `/calendar` and `/world/calendars` are missing from both the spec AND pywaclient

**Symptom**: The endpoints work in practice (probes confirmed full CRUD) but are documented nowhere.

**Fork patch**: Authored spec definitions locally based on probe evidence. Notes on quirks embedded in the schema descriptions — for example, the `folderId`-typing inconsistency (P2.7) and the requirement that `world.id` be provided as a nested object rather than a flat parameter on `PUT`.

**Recommendation**: Add to the canonical spec.

### P4.4 — `parts/timeline/schemas/era.ref.yml` exists but no `/era` endpoint is deployed

**Symptom**: Probed `/era`, `/eras`, `/timeline/era`, and `POST /timeline/eras` — all return 404. `pywaclient` has an `EraCrudEndpoint` class that references this schema, but the endpoint appears decommissioned or beta-only.

**December 2026**: Still no public era route. A timeline read at granularity 2 and 3 returns eras as references (`era.ref.yml` fields only). `PATCH /timeline` with `eras` returns HTML 500. `PUT /timeline` accepts an `eras` array and reads `eras` back as null. The web UI writes eras through a cookie-authenticated internal API that is not part of this public spec.

**Recommendation**: Either deploy a public era route or document eras as read-only references on the timeline.

### P4.5 — Folder `entityType` enum members with no backing endpoint

**Symptom**: `pywaclient`'s folder entity-type enum includes `HistoricalEntry`, `InteractiveTable`, `ContentTree`. None of these appear as endpoints or schemas in the current WA spec.

**Recommendation**: Clarify — are these real WA concepts (pending endpoint deployment), or dead references from an older architecture?

---

## P5 — Blocked on the outstanding `/image` outage

### P5.1 — `parts/image/schemas/image.yml` property-name suspects: `charater` (×2) and `gallieries` (×1)

**Symptom**: Three property names in `image.yml` appear to be typos: `charater` on lines 146 and 173, `gallieries` on line 148. The `$ref` targets they point at are correctly spelled (`character.ref.yml`, `gallery.yml`), which strongly suggests these are spec-side authoring typos rather than reflections of the server's actual JSON keys.

**Status**: Resolved in this fork on 2026-12-02, after P0.1 stopped reproducing. `GET /image?id=7812044` at granularities 2 and 3 returns `character` and `galleries`. It does not return `charater` or `gallieries`.

**Fork patch**: The keys in `ImageFull` and `ImageUpdate` are `character` and `galleries`.

**Recommendation**: Rename the keys in the published spec to match the live JSON.

---

## Related documents

- [`spec-patch-notes.md`](./spec-patch-notes.md) — per-patch root cause and evidence, keyed to the item numbers in this catalog.
- [`NOTICE.md`](./NOTICE.md) — license status, attributions, non-affiliation.
- [`README.md`](./README.md) — usage instructions, layout, contribution guidelines.
