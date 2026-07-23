# Widgets ⇄ Components

Flutter builds a **widget tree**; React Native builds a **component tree** (JSX). Read each row in
whichever direction you're porting. "Idiom notes" matter more than the raw mapping.

## Layout primitives

| Flutter | React Native | Idiom notes |
| --- | --- | --- |
| `Container` | `<View style={…}>` | `Container` bundles padding+margin+decoration+constraints. Split into `style` props; often no wrapper is needed at all. |
| `SizedBox(width/height)` | `<View style={{width,height}}>` or spacing | For gaps prefer `gap` on the parent flex, not spacer views. |
| `Padding` | `style={{padding…}}` | Rarely its own element in RN — fold into the child's style. |
| `Center` | `justifyContent:'center', alignItems:'center'` | RN centers via the parent's flex, not a wrapper. |
| `Align` | `alignSelf` / parent flex alignment | |
| `Row` | `<View style={{flexDirection:'row'}}>` | RN default `flexDirection` is `column`, Flutter has no default — always set it. |
| `Column` | `<View>` (default column) | |
| `Expanded` / `Flexible` | `style={{flex:1}}` | `Expanded` ≈ `flex:1`; `Flexible(flex:n)` ≈ `flex:n`. |
| `Stack` + `Positioned` | `position:'relative'` parent + `position:'absolute'` children | |
| `Wrap` | `flexWrap:'wrap'` | |
| `SafeArea` | `useSafeAreaInsets()` / `<SafeAreaView>` (react-native-safe-area-context) | |
| `SingleChildScrollView` | `<ScrollView>` | |
| `AspectRatio` | `style={{aspectRatio}}` | |
| `IntrinsicHeight`/`IntrinsicWidth` | (no direct equiv) | `// PORT-TODO:` — rethink with flex; RN has no intrinsic sizing pass. |

## Lists

| Flutter | React Native | Idiom notes |
| --- | --- | --- |
| `ListView(children:[…])` | `<ScrollView>` | Only for small, static lists. |
| `ListView.builder` | `<FlatList>` or `<FlashList>` (@shopify/flash-list) | Virtualized. Map `itemBuilder`→`renderItem`, `itemCount`→`data`. Prefer `FlashList` if the target repo uses it. |
| `ListView.separated` | `FlatList` + `ItemSeparatorComponent` | |
| `GridView` | `FlatList numColumns` / `FlashList` | |
| `SliverList`/`CustomScrollView` | `SectionList` or FlashList sections | `// PORT-TODO:` for complex sliver effects (pinned headers, custom scroll physics). |
| `RefreshIndicator` | `RefreshControl` on the list | |

## Interaction & gestures

| Flutter | React Native | Idiom notes |
| --- | --- | --- |
| `GestureDetector(onTap:)` | `<Pressable onPress>` | Prefer `Pressable`; it exposes pressed state for styling. |
| `InkWell` | `<Pressable>` + ripple (`android_ripple`) | |
| `ElevatedButton`/`TextButton` | `<Pressable>`/`<Button>` or a UI-lib button | RN's `<Button>` is minimal; most apps use a styled `Pressable`. |
| `Dismissible` | `Swipeable` (react-native-gesture-handler) | |
| `Draggable`/`DragTarget` | gesture-handler + reanimated | `// PORT-TODO:` non-trivial. |

## Text, image, media

| Flutter | React Native | Idiom notes |
| --- | --- | --- |
| `Text('x', style: TextStyle(...))` | `<Text style={…}>x</Text>` | In RN, text MUST be inside `<Text>`. No bare strings in `<View>`. Styles don't inherit down the tree the way you might expect — nested `<Text>` does inherit. |
| `RichText`/`TextSpan` | nested `<Text>` children | |
| `Image.asset` | `<Image source={require('…')} />` | |
| `Image.network` | `<Image source={{uri}} />` or `expo-image` | Prefer `expo-image` for caching. |
| `Icon(Icons.x)` | `@expo/vector-icons` / `expo-symbols` | Map Material icon → an icon set glyph. |
| `CircleAvatar` | `<Image>` with `borderRadius` | |

## Structural / scaffolding

| Flutter | React Native (Expo Router) | Idiom notes |
| --- | --- | --- |
| `Scaffold` | screen `<View style={{flex:1}}>` + `Stack.Screen` options | No `Scaffold` in RN — the router layout supplies the header/tabs. |
| `AppBar` | `Stack.Screen options={{ title, headerRight }}` | Configure via Expo Router screen options, not a widget. |
| `BottomNavigationBar` | `Tabs` layout (expo-router) | File-based `(tabs)/_layout.tsx`. |
| `Drawer` | `Drawer` layout (expo-router / react-navigation) | |
| `Dialog`/`showDialog` | `<Modal>` or a modal route (`app/…/modal.tsx`) | |
| `BottomSheet` | `@gorhom/bottom-sheet` | |
| `SnackBar` | toast lib (e.g. `sonner-native`) or custom | `// PORT-TODO:` pick a toast lib. |

## StatelessWidget / StatefulWidget

- `StatelessWidget` → a function component that returns JSX.
- `StatefulWidget` + `State` → a function component with hooks. `initState`→`useEffect(fn, [])`,
  `dispose`→the `useEffect` cleanup return, `setState`→`useState`/`useReducer` setters,
  `didUpdateWidget`→`useEffect` with deps, `build`→the returned JSX.
- Constructor params / `widget.foo` → component `props`.
- See `references/language.md` for the class-vs-function mechanics.
