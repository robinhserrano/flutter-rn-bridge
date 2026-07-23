---
description: Inventory a Flutter/RN app area and produce an ordered port checklist
argument-hint: <source-dir>
---

Use the **port-bridge** skill to plan porting a whole app or feature area at `$ARGUMENTS`.

1. **Detect direction** and state it.
2. **Inventory** the source tree: list screens/routes, state units (blocs/stores), repositories &
   models, shared UI, and third-party packages. Use fan-out reads; you may dispatch the
   `port-source-reader` subagent for large trees.
3. **Group into independently-portable units** and order them **dependencies-first**:
   1. Models / DTOs / pure logic (least framework baggage — port first).
   2. Data layer: repositories, API clients, storage.
   3. State units (blocs/stores/notifiers).
   4. Shared UI / theme.
   5. Screens & navigation (last — they depend on all the above).
4. Write an **ordered port checklist** as a markdown file (default
   `PORT-PLAN.md` in the target repo root, or a path the user names). Each item:
   - `- [ ] <unit>` — source path(s) → target path(s), the `/port` command to run, key package
     equivalents needed, and known `PORT-TODO` risks.
5. Call out **package installs** required up front (from `references/packages.md`) and any
   architecture decisions the user should make before starting (state lib, storage, nav shape).

Keep the plan lean and mergeable — small units the user can port and verify one at a time. Do NOT
port any code in this command; produce only the plan.
