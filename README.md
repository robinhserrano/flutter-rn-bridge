# flutter-rn-bridge

A Claude Code plugin for **porting code between Flutter and React Native — in either
direction.** It helps you *read* source in one framework and *reimplement* it idiomatically
in the other. It is **not a transpiler**: instead of mechanically converting syntax, it
understands what the source does and writes the equivalent the way a native engineer in the
target framework would.

Think of it as a companion for the "I need to read this Flutter app and build the React Native
version" (and vice versa) task.

## What's inside

- **`port-bridge` skill** — the brain. A short workflow (detect direction → analyze → map →
  reimplement → verify) plus six on-demand concept-mapping references:
  - `widgets.md` — Flutter widgets ↔ RN components (layout, lists, gestures, text/image, scaffolding)
  - `state-and-data.md` — Bloc/Cubit/Riverpod ↔ Zustand/hooks, repositories, async data, forms
  - `navigation.md` — GoRouter/Navigator ↔ Expo Router / React Navigation
  - `styling.md` — ThemeData/EdgeInsets/flex ↔ StyleSheet/flexbox, theming, responsive
  - `packages.md` — pub.dev ↔ npm equivalents
  - `language.md` — Dart ↔ TypeScript idioms
- **Commands**
  - `/port-analyze <path>` — read-only "porting brief": structure, state, data, deps, a concept-map
    table, and open questions. Writes no code.
  - `/port <source-path> [target-path]` — assisted reimplementation of a file/feature. Emits
    idiomatic target code with `// PORT-TODO:` markers where no clean 1:1 mapping exists, then
    typechecks/lints the output.
  - `/port-plan <dir>` — inventory a whole app/feature area and produce a dependency-ordered port
    checklist (models → data → state → UI → screens).
- **`port-source-reader` agent** — a read-only analyzer for large widget/component trees.

The RN side is grounded in the modern Expo stack (Expo Router, Zustand, TanStack Query,
react-hook-form + zod, MMKV / expo-secure-store, TypeScript); the Flutter side in common VGV
conventions (GoRouter, Bloc/Cubit or Riverpod, repository layer, layered packages).

## Install

```
/plugin marketplace add robinhserrano/flutter-rn-bridge
/plugin install port-bridge@flutter-rn-bridge
/reload-plugins
```

Then, in any repo:

```
/port-analyze app/index.tsx          # understand a file before porting
/port lib/widgets/intention_form.dart # reimplement it in the other framework
/port-plan features/room              # plan a whole feature-area port
```

The `port-bridge` skill also triggers automatically when you ask Claude to "port this Flutter
widget to React Native", "convert this component to Flutter", etc.

## How it works

1. **Detect direction** — `.dart` / `pubspec.yaml` ⇒ Flutter→RN; `.tsx` / `package.json` ⇒ RN→Flutter.
2. **Analyze** — read and understand the source before writing anything.
3. **Map** — look up each concern in the relevant reference table.
4. **Reimplement** — write clean, idiomatic target code; flag genuine gaps as `// PORT-TODO:`.
5. **Verify** — `tsc --noEmit` / `expo lint` on the RN side, `dart analyze` on the Flutter side.

## Scope & non-goals

- Not a one-click transpiler and not a build tool — output is human-reviewed idiomatic code.
- The mapping tables cover the common cases; edge cases (complex slivers, heavy animations,
  native modules / platform channels) are surfaced as `// PORT-TODO:` rather than guessed.

## License

MIT — see [LICENSE](LICENSE).
