# Styling, layout & theming ⇄

Both use **flexbox**, which makes layout the most portable concern. The big differences: Flutter
styles are constructor args on widgets; RN uses `StyleSheet`/style objects. Units differ, and
defaults differ.

## Units & defaults

| Concept | Flutter | React Native |
| --- | --- | --- |
| Length unit | logical pixels (double) | density-independent pixels (number) — effectively the same |
| Default `flexDirection` | none (Row/Column chosen explicitly) | `column` — **always set `flexDirection:'row'` when porting a `Row`** |
| Default `alignItems` | must be set | `stretch` |
| Box model | `Container` bundles everything | separate style keys; no `Container` |
| Missing values | required-ish | most style keys optional |

## Layout mapping

| Flutter | React Native |
| --- | --- |
| `mainAxisAlignment` | `justifyContent` |
| `crossAxisAlignment` | `alignItems` |
| `MainAxisAlignment.spaceBetween` | `justifyContent:'space-between'` |
| `Expanded`/`flex` | `flex:n` |
| `EdgeInsets.all(8)` | `padding:8` |
| `EdgeInsets.symmetric(h,v)` | `paddingHorizontal`/`paddingVertical` |
| `EdgeInsets.only(left:)` | `paddingLeft` (or `paddingStart` for RTL) |
| `mainAxisSize: MainAxisSize.min` | (no direct equiv — flex shrinks by content by default) |
| `spacing:` on Row/Column (Flutter 3.27+) | `gap:` |

## Decoration / visuals

| Flutter (`BoxDecoration` / `TextStyle`) | React Native (style object) |
| --- | --- |
| `color:` | `backgroundColor:` (view) / `color:` (text) |
| `borderRadius: BorderRadius.circular(8)` | `borderRadius:8` |
| `border: Border.all(...)` | `borderWidth` + `borderColor` |
| `boxShadow:` | `shadowColor/Offset/Opacity/Radius` (iOS) + `elevation` (Android) |
| `gradient:` | `expo-linear-gradient` (`// PORT-TODO:` add dep) |
| `TextStyle(fontSize, fontWeight, color)` | `{fontSize, fontWeight:'600', color}` |
| `FontWeight.w600` | `fontWeight:'600'` |
| `TextAlign.center` | `textAlign:'center'` |
| `opacity` widget | `style={{opacity}}` |
| `Transform` | `transform:[{translateX},{rotate},…]` |

## Theming

| Flutter | React Native (this stack) | Notes |
| --- | --- | --- |
| `ThemeData` / `Theme.of(context)` | a theme object + `useColorScheme()` | RN has no built-in ThemeData; use a constants module or a theme context. |
| `ColorScheme` | exported color constants / theme object | |
| `TextTheme` | typography constants | |
| `Theme.of(context).colorScheme.primary` | `theme.colors.primary` (your theme module) | |
| light/dark via `ThemeMode` | `useColorScheme()` returns `'light'|'dark'` | Drive a theme object off it. |
| `MediaQuery.of(context).size` | `useWindowDimensions()` | |
| `MediaQuery ... padding` (notch) | `useSafeAreaInsets()` | react-native-safe-area-context. |

## Responsive & platform

| Flutter | React Native |
| --- | --- |
| `LayoutBuilder` | `onLayout` callback + state, or `useWindowDimensions` |
| `Platform.isIOS` | `Platform.OS === 'ios'` (from `react-native`) |
| `kIsWeb` | `Platform.OS === 'web'` |
| adaptive widgets (`.adaptive`) | `Platform.select({ios,android})` |

## StyleSheet idiom

RN convention: define styles once with `StyleSheet.create({...})` at module bottom and reference
`styles.x`, rather than inline objects, for anything non-trivial. When porting Flutter's inline
constructor styling, collect repeated styles into a `StyleSheet`. Reverse direction: a `StyleSheet`
entry becomes the widget's constructor args (there's no shared stylesheet in Flutter — consider a
reusable widget or a `ThemeExtension` instead).
