---
name: tripothon-assets
description: "Use and verify existing Tripo Studio/API assets for a Chapter Zero entry, including proof, local optimization, material/rig integration and approved-budget planning."
---

# Asset selection and integration

1. Inventory legitimate existing generations: exported meshes, source references, Studio links, API task records and screenshots. Copy source/export IDs to an asset ledger; preserve original files and distinguish source from optimized derivatives. Record generation date or unknown and classify pre-jam/new work; do not imply pre-jam usage alone satisfies the contest.
2. Map each required gameplay/scene asset to existing suitable content. Prefer existing approved sources, local adaptation or permitted third-party assets; disclose all origins. Record the actual authorized credit budget, default to zero new spending, and present an itemized cost for explicit approval before any billable tool call. If using Tripo plugin later, load its actual current skill and obey its cost/auth rules. Do not assume MCP-generated assets appear in Studio.
3. For each imported model, inspect geometry and topology appropriate to its purpose, scale/axis, pivots, material and texture references, normals, transparency, collisions, animation skeleton/clip compatibility and license. Check the actual target runtime and format, not a screenshot of an external editor alone.
4. Optimize to measured project budgets: remove unused data, reuse geometry/materials, choose texture size and LOD/instancing where justified. Keep high-quality source untouched. Measure draw calls, load time or memory when relevant. Test visual integrity after conversion.
5. Capture in-game evidence: asset ID -> original Studio/API evidence -> transformed file -> actual visible use/purpose -> screenshot/build hash. Record AI/third-party tools and changes. Never include API keys, unrelated private account data, invented task IDs or generated-but-unused claims.

**Exit:** every selected in-game Tripo asset maps to authentic proof or a flagged gap, imports successfully on the declared target, and is recorded in the provenance ledger. Use tripothon-evidence to build the submission packet.
