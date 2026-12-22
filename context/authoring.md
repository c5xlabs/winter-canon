# Authoring the canon

What a convention must be to belong in the canon, and how it is written and routed.

## The admission bar

A convention earns a place in the canon only if it is true of *every* harness, independent of language, project, or
workflow. If a rule only holds for one language's code, one project's architecture, or one team's workflow, it belongs
in the consuming harness, not here. When in doubt, keep it out — the canon's value is that a reader can trust every rule
in it applies to them.

## Voice and shape

Each convention follows the slot skeleton, stable-id scheme, and file-kind exemptions owned by
[`rule-shape.md`](../rule-shape.md) (`canon:rule-shape`), in the voice [`voice.md`](../voice.md) sets for all governance
context. Read those and [`principles.md`](../principles.md) — the authoring rules this repo holds itself to — before
editing any convention here. Match the shape of the closest existing sibling.

## Routing

The routing table ([`routing.md`](../routing.md)) is the router: every row states *when to read* the target, never *what
is inside* it. Adding, moving, or removing a convention file updates its routing row in the same change.
[`index.md`](../index.md) is the entry point a consuming harness links or imports — a two-line descriptor that points at
the routing table and carries nothing else (`canon:auto-load-tax`).
