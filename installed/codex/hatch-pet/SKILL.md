---
name: hatch-pet
description: Create, repair, validate, and package a Codex pet while preserving its
  requested identity and animation semantics.
---

# Hatch Pet
Use the existing scripts, assets and QA contract; do not rebuild the sprite pipeline from scratch. Preserve the supplied subject, style, props and requested behavior.

## Route by task
- Setup and actual runtime discovery: [setup](references/setup.md).
- An unspecified company/brand avatar: [brand discovery](references/brand.md). Skip for a concrete subject or reference.
- New generation: [visual contract](references/visual-contract.md), then [generation](references/generation.md).
- Look directions and their independent semantic verification: [directions](references/directions.md).
- Repair and final packaging: [repair and acceptance](references/repair-and-acceptance.md).
- Long runs or repeated failure: [progress and recovery](references/progress-and-recovery.md).
- Delegated image generation or blind review when available and authorized: [worker briefs](references/workers.md). Preserve the required independence of blind reviews; do not claim a self-review was independent.

## Essential invariants
Final v2 output uses 192×208 cells in an 8×11 atlas, exactly 1536×2288, with spriteVersionNumber 2. The 8×9 atlas is intermediate only. Preserve [animation row semantics](references/animation-rows.md).
Use the current imagegen tool and its supported reference-image inputs for visual generation; use the packaged deterministic scripts for geometry and assembly. Do not invent unsupported image tool arguments or select a model unavailable in this environment.
Each distinct animation state and coherent look row must satisfy its actual source and frame contract. Inspect identity, direction, clipping, attachment, continuity, transparency and unused cells. Keep deterministic and visual evidence separate. Fix real failures; record justified warnings rather than retrying indefinitely.
Before packaging, run the required v2 validation and inspect contact sheets and motion previews. Preserve source manifests and approved row images needed for repair. Report a pet as installed or active only after the corresponding package or app state is verified.
