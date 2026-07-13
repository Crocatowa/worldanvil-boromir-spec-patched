# NOTICE

## What this is

A community-maintained patch on top of the World Anvil (Boromir) public OpenAPI 3.0.3 specification. The upstream spec is published by World Anvil at:

- Manifest: `https://wa-cdn.nyc3.cdn.digitaloceanspaces.com/assets/prod/boromir-documentation/swagger/openapi.yml`
- Documentation: `https://www.worldanvil.com/api/external/boromir/documentation`

This fork applies bundle-local fixes for issues that block strict OpenAPI 3.0.3 validation, block `openapi-generator` code generation, or misrepresent the API's runtime behavior. Every fix is documented alongside root-cause evidence in [UPSTREAM_ISSUES.md](./UPSTREAM_ISSUES.md) and [spec-patch-notes.md](./spec-patch-notes.md).

## What this is not

- **Not official.** World Anvil did not author, review, or endorse these patches.
- **Not affiliated.** The maintainers are independent Grandmaster-tier API consumers, not World Anvil staff or contractors.
- **Not a replacement for the upstream spec.** When World Anvil publishes updates — including their acknowledged API overhaul work — this fork should be reconciled against upstream. Consumers should treat this as a bridge, not a source of truth.

## World Anvil API license terms apply

The upstream spec is © World Anvil. This fork's derivative work is distributed with explicit understanding that WA's license binds downstream use.

The World Anvil API license (as published on their documentation site) governs any use of the API this spec describes:

> "This API and all its contents cannot be used for any sort of commercial project without prior authorization by World Anvil."
>
> "Anything created using the API falls under this licence as well."

This fork does not modify or override those terms. If you use this spec to build a client, contact WA about your project, or otherwise operate against their API, WA's terms bind you. This fork's maintainers cannot grant permissions we don't have.

## License status

**No formal software license is attached to this fork.** The patches are offered in good faith for community use against the constraints described in the "World Anvil API license terms apply" section above.

Absence of a formal license means a strict reading defaults to "all rights reserved." That is not the maintainers' intent. The intent is:

- **Personal, hobby, and non-commercial use is expected and welcome.**
- **Commercial use requires authorization from World Anvil, per WA's original license — not from this fork's maintainers.**
- **Modifications and re-distribution are OK provided you retain this NOTICE and don't imply WA endorsement of your derivative.**

If you need a formal grant (e.g. for corporate compliance), open an issue and we'll consider adding a license family that fits the constraint. Until then, use judgment.

## Reporting issues

- **Bugs in this fork's patches** — open an issue on this repository.
- **Bugs in the upstream WA spec or API** — file with World Anvil directly via their Discord `#api-development` channel. Consult [UPSTREAM_ISSUES.md](./UPSTREAM_ISSUES.md) first to check whether the issue is already documented here.
