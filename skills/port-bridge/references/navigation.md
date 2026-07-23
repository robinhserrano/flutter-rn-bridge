# Navigation & routing ⇄

Flutter routing is **imperative/declarative in code** (GoRouter route table, or `Navigator.push`).
Expo Router is **file-based** — the file tree *is* the route table. Porting direction matters a lot
here because you're translating between "routes declared in a list" and "routes = files".

## Core mapping

| Flutter (GoRouter) | React Native (Expo Router) | Idiom notes |
| --- | --- | --- |
| `GoRoute(path:'/home', builder:)` | `app/home.tsx` | The file path is the route. `/` → `app/index.tsx`. |
| `GoRoute(path:'/user/:id')` | `app/user/[id].tsx` | Dynamic segment → `[param].tsx`. Read via `useLocalSearchParams()`. |
| nested `routes:` under a shell | `app/(group)/_layout.tsx` + children | Route groups `(group)` don't add a URL segment. |
| `ShellRoute` (persistent nav) | `_layout.tsx` with `<Stack>`/`<Tabs>`/`<Drawer>` | The layout file renders the navigator. |
| `context.go('/home')` | `router.replace('/home')` | `go` replaces the stack. |
| `context.push('/home')` | `router.push('/home')` or `<Link href>` | |
| `context.pop()` | `router.back()` | |
| `GoRouterState.pathParameters['id']` | `useLocalSearchParams<{id:string}>()` | |
| query params `?q=` | `useLocalSearchParams()` (same hook) | |
| `redirect:` guard | `<Redirect href>` in a layout, or a guard effect | Auth gating: check session in `_layout.tsx`, render `<Redirect>` or `<Stack.Protected>`. |
| `Navigator.push(MaterialPageRoute(...))` | `router.push('/route')` | Prefer named/file routes over anonymous. |
| `showModalBottomSheet` / full-screen dialog | `app/modal.tsx` with `presentation:'modal'` | Set in the parent layout's `Stack.Screen options`. |
| deep links (`GoRouter` + uni_links) | `expo-linking` + Expo Router (automatic) | Expo Router derives deep links from the file tree; configure `scheme` in `app.json`. |
| `AppBar`/back button | `Stack.Screen options={{ title, headerBackVisible }}` | Header config lives in screen options, not a widget. |
| bottom tabs | `app/(tabs)/_layout.tsx` with `<Tabs>` | Each tab is a file in the group. |

## Passing data between routes

- **Flutter:** constructor args on the widget, or `extra`/path params in GoRouter.
- **RN:** URL/search params only carry serializable data. For rich objects, pass an id in the URL
  and refetch (TanStack Query), or hold it in a store. Do NOT stuff objects into params.
- `// PORT-TODO:` whenever the source passes a non-serializable object through navigation — it needs
  an id-based refetch or a shared store on the RN side.

## Reverse (RN → Flutter)

- Each `app/**/**.tsx` route file → a `GoRoute` entry (build the route table from the file tree).
- `[id].tsx` → `path:'/user/:id'`; `(group)` → nested routes under a `ShellRoute`/parent.
- `_layout.tsx` navigator → `ShellRoute` (Stack), tab shell, or `Drawer`.
- `useLocalSearchParams` → `state.pathParameters` / constructor args.
- `<Redirect>` / protected routes → GoRouter `redirect:`.
