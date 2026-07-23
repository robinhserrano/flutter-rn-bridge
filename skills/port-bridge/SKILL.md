---
name: port-bridge
description: Port/convert/translate code between Flutter and React Native in either direction (Flutter→RN or RN→Flutter, Dart↔TSX, widget↔component). Use when reading source in one framework to reimplement it idiomatically in the other. Provides concept-mapping tables for widgets/components, state & data, navigation, styling, packages, and Dart↔TypeScript language idioms.
---

# port-bridge — Flutter ⇄ React Native reimplementation

This skill helps you **read source in one framework and reimplement it idiomatically in the
other**. It is NOT a transpiler. Do not translate syntax token-by-token. Understand what the
source does, then write the equivalent the way a native engineer in the target framework would.

RN grounding assumes the modern Expo stack (Expo Router, Zustand, TanStack Query,
react-hook-form + zod, MMKV/expo-secure-store, TypeScript). Flutter grounding assumes VGV
conventions (GoRouter, Bloc/Cubit or Riverpod, repository layer, layered packages).

## The 5-step workflow

1. **Detect direction** — decide source and target (rules below). State it explicitly.
2. **Analyze** — read the source and understand it before writing anything: the UI tree, state,
   side-effects, data flow, navigation, and external dependencies. For a whole feature, read its
   collaborators too. Do not skip this to jump to code.
3. **Map** — for each concern in the source, look up the idiomatic target equivalent in the
   relevant reference file (index below). Load only the files you need.
4. **Reimplement** — write clean, idiomatic target code. Where no 1:1 mapping exists or a human
   must decide (a native-only plugin, an ambiguous state pattern, a platform channel), leave a
   `// PORT-TODO: <what and why>` marker instead of guessing.
5. **Verify** — typecheck/lint the output in its own toolchain (`tsc --noEmit` / `expo lint` on
   the RN side, `dart analyze` on the Flutter side). Report what you couldn't fully map.

## Direction auto-detection

- Source path ends in `.dart`, or a `pubspec.yaml` is in the tree ⇒ **source = Flutter, target = React Native**.
- Source path ends in `.ts/.tsx/.js/.jsx`, or a `package.json`/`app.json` is in the tree ⇒ **source = React Native, target = Flutter**.
- A pasted snippet: infer from syntax (`Widget build(` / `StatelessWidget` ⇒ Flutter; JSX / `export default function` ⇒ RN).
- If genuinely ambiguous, ask the user which direction they want.

The mapping tables are symmetric — read each row left-to-right or right-to-left as needed.

## Reference index — load on demand

Read the file for the concern you are currently porting; don't preload all of them.

| Concern | File |
| --- | --- |
| UI tree: widgets ↔ components, layout primitives, lists, gestures, text/image | `references/widgets.md` |
| State mgmt, repositories, async data, forms | `references/state-and-data.md` |
| Routing, params, nested layouts, guards, deep links | `references/navigation.md` |
| Theming, spacing, flex, responsive, dark mode | `references/styling.md` |
| pub.dev ↔ npm package equivalents | `references/packages.md` |
| Dart ↔ TypeScript language idioms | `references/language.md` |

## Principles

- **Idiomatic over literal.** A Flutter `Column` is not always a `<View>` — it may be a fragment,
  a `FlatList`, or nothing. Choose what a native engineer would write.
- **Preserve behavior, not structure.** Match observable behavior (layout, navigation, data,
  edge cases), not the source's file/class shape.
- **Map the architecture too.** A Bloc becomes a Zustand store or hook; a repository stays a
  repository; a GoRouter route becomes an Expo Router file. Don't flatten layered code into one blob.
- **Flag, don't fabricate.** Native modules, platform channels, and framework-only features get a
  `// PORT-TODO:` and a note in your summary — never a plausible-looking stub presented as done.
- **Match the target's conventions**, including the destination repo's existing patterns if porting
  into an existing codebase (check its package.json / pubspec.yaml first).
