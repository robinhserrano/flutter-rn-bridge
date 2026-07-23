---
description: Read Flutter or RN source and emit a porting brief (no code written)
argument-hint: <path-to-source-file-or-dir>
---

Use the **port-bridge** skill.

Analyze the source at `$ARGUMENTS` to prepare it for porting between Flutter and React Native.
This is a **read-only understanding step — write NO target code.**

1. **Detect direction** using port-bridge's rules and state it (e.g. "Flutter → React Native").
2. **Read** the file(s). If it's a feature/dir, also read its key collaborators (state, repos,
   models, routes it references) enough to understand behavior. For a large widget/component tree,
   you may dispatch the `port-source-reader` subagent.
3. Produce a **Porting Brief** with these sections:
   - **Summary** — what this screen/component/module does, in 2–3 sentences.
   - **Structure** — the UI tree / component hierarchy as a short outline.
   - **State & side-effects** — local state, stores/blocs, lifecycle effects, subscriptions.
   - **Data flow** — repositories, network/async calls, forms, persistence.
   - **Navigation** — routes in/out, params, guards.
   - **External dependencies** — packages used, mapped to their target equivalents (cite
     `references/packages.md`).
   - **Concept map** — a table: `Source construct | Target equivalent | Notes`, one row per notable
     construct, referencing the relevant port-bridge reference file.
   - **Open questions / risks** — anything with no clean 1:1 mapping (native modules, platform
     channels, non-serializable nav args, complex slivers/animations). Mark each as a would-be
     `PORT-TODO`.

Keep it scannable. End by telling the user they can run `/port $ARGUMENTS` to generate the code.
