# Dart ⇄ TypeScript language idioms

Port semantics, not syntax. Both are typed, class-capable, async/await languages, so most logic
translates cleanly. Watch the traps noted below.

## Types & null safety

| Dart | TypeScript | Notes |
| --- | --- | --- |
| `String? name` | `name?: string` / `string | null` | Dart `?` ≈ TS optional/nullable. |
| `name!` (bang) | `name!` (non-null assertion) | Same idea; avoid in favor of narrowing. |
| `name ?? 'x'` | `name ?? 'x'` | Null-coalescing identical. |
| `obj?.field` | `obj?.field` | Optional chaining identical. |
| `late final x` | assign-once `const`/`let` | No exact analog; often just `const` after init. |
| `dynamic` | `any` / `unknown` | Prefer `unknown` and narrow. |
| `Object?` | `unknown` | |
| `is`/`as` casts | `x instanceof T` / `x as T` | Runtime type checks differ — TS `as` is compile-time only. |

## Classes, data & unions

| Dart | TypeScript |
| --- | --- |
| `class Foo { final int x; const Foo(this.x); }` | `class Foo { constructor(readonly x: number) {} }` or `type Foo = { x: number }` |
| `copyWith` (freezed) | spread: `{ ...foo, x: 1 }` |
| `sealed class` + `switch` pattern match | discriminated union + `switch (v.kind)` |
| `enum Status { a, b }` | `type Status = 'a' | 'b'` (string union preferred) or `enum` |
| `factory Foo.fromJson(json)` | `const fromJson = (j): Foo => …` / `FooSchema.parse(j)` (zod) |
| named constructors | static factory functions |
| `abstract class` / `interface` | `interface` / `abstract class` |
| mixins (`with`) | composition / higher-order functions (no direct mixin) |
| extension methods | standalone functions or module augmentation |
| operator overloading | not available — use methods |

## Functions & async

| Dart | TypeScript |
| --- | --- |
| `Future<T>` / `async`/`await` | `Promise<T>` / `async`/`await` (same) |
| `Stream<T>` / `async*` / `yield` | `AsyncIterable` / `async function*` / `yield` |
| `Future.wait([...])` | `Promise.all([...])` |
| named params `({required this.x})` | options object `({ x }: { x: T })` |
| optional positional `[int x = 0]` | default params `x = 0` |
| arrow `=>` (expression body) | arrow `=>` (same) |
| `void Function()` typedef | `() => void` type |
| cascade `..` | no equivalent — chain or a temp var |

## Collections

| Dart | TypeScript |
| --- | --- |
| `List<T>` | `T[]` / `Array<T>` |
| `Map<K,V>` | `Map<K,V>` or `Record<K,V>` object |
| `Set<T>` | `Set<T>` |
| `.map/.where/.reduce` | `.map/.filter/.reduce` (`where`→`filter`) |
| `.firstWhere` | `.find` |
| spread `[...a, ...b]` | spread `[...a, ...b]` (same) |
| collection-if / collection-for | `.map`, `&&`, ternary in JSX |
| `list.isEmpty` | `arr.length === 0` |

## Common traps

- **String interpolation:** Dart `'$x ${y.z}'` → TS template ``` `${x} ${y.z}` ``` (backticks).
- **Equality:** Dart `==` can be overridden (value equality via `equatable`/`freezed`); JS `===` is
  reference equality for objects — replicate value equality explicitly if the source relied on it.
- **Integer vs number:** Dart has `int`/`double`; TS has one `number`. Watch integer division `~/`
  → `Math.trunc(a / b)`.
- **Immutability:** `const`/`final` collections in Dart are deeply immutable; JS `const` only fixes
  the binding. Use `readonly`/`as const`/`Object.freeze` or a discipline of non-mutation.
- **`switch` exhaustiveness:** Dart sealed switches are exhaustive; in TS add a `never` default case
  to get the same compile-time guarantee.
- **No named args in TS:** convert Dart named params to a single options object.
