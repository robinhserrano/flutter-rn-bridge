---
description: Reimplement a Flutter/RN file idiomatically in the other framework
argument-hint: <source-path> [target-path]
---

Use the **port-bridge** skill to reimplement source in the other framework.

Arguments: `$ARGUMENTS` — first token is the **source path** (or paste of source), optional second
token is the **target path** to write to.

Follow port-bridge's 5-step workflow:

1. **Detect direction** and state it.
2. **Analyze** the source (as in `/port-analyze`) — understand before writing. Load only the
   reference files for the concerns this file actually uses.
3. **Map** each concern to its idiomatic target equivalent.
4. **Reimplement** — write **clean, idiomatic target code**, not a token-by-token transpilation:
   - Match the target framework's conventions AND, if a target path lives in an existing repo, that
     repo's existing patterns (check its `package.json` / `pubspec.yaml` and neighboring files first).
   - Keep architecture layered: repos→repos, view-state→store/hook or Bloc/Notifier, route→route.
   - Where no clean mapping exists or a human must decide, insert a `// PORT-TODO: <what & why>`
     comment rather than fabricating a stub that looks finished.
   - If a target path was given, write the file(s). Otherwise show the code and ask where to put it.
5. **Verify** — after writing, typecheck/lint in the target toolchain:
   - RN target: `npx tsc --noEmit` and/or `expo lint` on the new file.
   - Flutter target: `dart analyze` on the new file.
   Report results.

Finish with a short **Port report**: what was ported, every `PORT-TODO` left and why, any package
equivalents the user must install, and anything you couldn't fully map.
