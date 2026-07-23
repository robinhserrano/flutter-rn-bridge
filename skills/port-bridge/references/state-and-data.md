# State, data & forms ⇄

Map the **architecture**, not just the syntax. Layered code stays layered: repositories stay
repositories, view-state stays view-state.

## Local / view state

| Flutter | React Native | Idiom notes |
| --- | --- | --- |
| `setState` in a `StatefulWidget` | `useState` / `useReducer` | One `useState` per independent piece of state, or one `useReducer` for a small state machine. |
| `ValueNotifier` / `ChangeNotifier` | `useState` or a small Zustand store | |
| `Cubit<State>` | Zustand store (`create<State>()`) OR a custom hook | A Cubit's methods → store actions; `emit(newState)` → `set(partial)`. |
| `Bloc<Event,State>` | `useReducer` + dispatch, or Zustand with action methods | Events → action types/methods; `on<Event>` handlers → reducer cases / store actions. Keep the state shape. |
| `Riverpod Provider`/`Notifier` | Zustand store or React Context + hook | `ref.watch` → subscribe/selector; `ref.read` → `store.getState()`. |
| `InheritedWidget` / `Provider` (DI) | React Context provider + `useContext` | For app-wide singletons prefer a module-level store over Context. |

### Cubit → Zustand shape example (concept, not literal)
- Flutter: `class CounterCubit extends Cubit<int> { CounterCubit():super(0); void inc()=>emit(state+1); }`
- RN: `const useCounter = create<{count:number; inc:()=>void}>((set)=>({ count:0, inc:()=>set(s=>({count:s.count+1})) }))`

Going the other way, a Zustand store becomes a `Cubit`/`Notifier` whose fields are the state and
whose methods call `emit`/`state = state.copyWith(...)`.

## Async / server data

| Flutter | React Native | Idiom notes |
| --- | --- | --- |
| `Future<T>` | `Promise<T>` | `async`/`await` is the same in both. |
| `Stream<T>` | `AsyncIterable` / callback / observable | For UI subscriptions, a Stream often becomes a Zustand subscription or a query subscription. |
| `FutureBuilder` | TanStack Query `useQuery` | Map loading/error/data snapshot → `{ isPending, error, data }`. |
| `StreamBuilder` | `useQuery` with subscription, or `useState`+effect | |
| Repository returning `Future` | Repository returning `Promise` (keep `data/repositories/` layer) | Repositories are framework-agnostic — port almost 1:1, swap the HTTP/storage client. |
| `dio`/`http` call | `fetch` (or the query fn inside `useQuery`) | See `references/packages.md`. |
| mutation via repo method | TanStack `useMutation` | `onSuccess`→invalidate queries. |

**Data layer tip:** repositories, models, and DTOs are the *easiest* things to port and should go
first — they carry little framework baggage. Do them before UI.

## Models / immutability

| Flutter | React Native |
| --- | --- |
| `freezed` / `@immutable` class + `copyWith` | a `type`/`interface` + spread `{...obj, field}` |
| `fromJson`/`toJson` | zod schema `.parse()` / plain mappers |
| `sealed class` union | discriminated union (`{ kind: 'a' } | { kind: 'b' }`) |

See `references/language.md` for details.

## Forms & validation

| Flutter | React Native (this stack) | Idiom notes |
| --- | --- | --- |
| `Form` + `GlobalKey<FormState>` | `useForm()` (react-hook-form) | |
| `TextFormField(validator:)` | `<Controller>` + zod schema via `@hookform/resolvers/zod` | Move validators into a zod schema. |
| `form.validate()` | `handleSubmit(onValid)` | |
| `onSaved` / controllers | RHF `control` + `field.onChange` | |
| custom `FormField` | controlled component wrapped in `<Controller>` | |

Reverse (RN→Flutter): a zod schema becomes field-level `validator:` functions (or a shared
validation function); `useForm` state becomes a `Form` + `TextEditingController`s.

## Persistence / storage

| Flutter | React Native | Notes |
| --- | --- | --- |
| `shared_preferences` | `react-native-mmkv` | Sync KV. |
| `flutter_secure_storage` | `expo-secure-store` | Secrets/tokens. |
| `hive`/`isar`/`sqflite` | `expo-sqlite` / WatermelonDB / MMKV | `// PORT-TODO:` pick based on complexity. |
| `path_provider` files | `expo-file-system` | |

## Side effects & lifecycle

| Flutter | React Native |
| --- | --- |
| `initState` | `useEffect(fn, [])` |
| `dispose` | `useEffect`'s cleanup `return () => {…}` |
| `didChangeDependencies` | `useEffect` with the dep in the array |
| `WidgetsBinding.addPostFrameCallback` | `useEffect` (runs after paint) / `requestAnimationFrame` |
| `AppLifecycleState` (resume/pause) | `AppState` from `react-native` |
