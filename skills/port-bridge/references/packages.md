# Package equivalents: pub.dev ⇄ npm

Nearest-idiom equivalents. Not exhaustive — when a package isn't listed, search pub.dev / npm for
the closest maintained option and leave a `// PORT-TODO:` noting the choice. Prefer Expo-managed
modules on the RN side (they work without native config).

## Navigation & routing
| Flutter (pub.dev) | React Native (npm) |
| --- | --- |
| `go_router` | `expo-router` |
| `auto_route` | `expo-router` (file-based) |
| Navigator 2.0 | `expo-router` / `@react-navigation/*` |

## State management
| Flutter | React Native |
| --- | --- |
| `flutter_bloc` / `bloc` | `zustand` (+ `useReducer`) |
| `provider` | React Context / `zustand` |
| `riverpod` / `flutter_riverpod` | `zustand` / `jotai` |
| `get` (GetX) | `zustand` + `expo-router` |
| `mobx` | `mobx` + `mobx-react-lite` (exists in both) |

## Data / network / async
| Flutter | React Native |
| --- | --- |
| `dio` / `http` | `fetch` (built-in) / `axios` |
| `retrofit` | `@tanstack/react-query` + typed client |
| `freezed` | `zod` (+ TS types) |
| `json_serializable` | `zod` schemas / manual mappers |
| `equatable` | structural equality / `fast-deep-equal` |
| `rxdart` | `rxjs` |
| `supabase_flutter` | `@supabase/supabase-js` |

## Storage / persistence
| Flutter | React Native |
| --- | --- |
| `shared_preferences` | `react-native-mmkv` |
| `flutter_secure_storage` | `expo-secure-store` |
| `hive` / `isar` | `expo-sqlite` / `react-native-mmkv` |
| `sqflite` / `drift` | `expo-sqlite` / `drizzle-orm` / WatermelonDB |
| `path_provider` | `expo-file-system` |

## UI / media
| Flutter | React Native |
| --- | --- |
| `cached_network_image` | `expo-image` |
| `flutter_svg` | `react-native-svg` |
| `lottie` | `lottie-react-native` |
| `shimmer` | `react-native-skeleton-placeholder` / custom |
| `image_picker` | `expo-image-picker` |
| Material `Icons` | `@expo/vector-icons` / `expo-symbols` |
| `flutter_slidable` | `react-native-gesture-handler` Swipeable |
| `flutter_local_notifications` | `expo-notifications` |

## Animation / gestures
| Flutter | React Native |
| --- | --- |
| implicit/explicit animations | `react-native-reanimated` |
| `AnimationController` | `useSharedValue` + `withTiming/withSpring` (reanimated) |
| `Hero` | `react-native-shared-element` / reanimated shared transitions |
| gesture arena / `GestureDetector` | `react-native-gesture-handler` |
| `rive` | `rive-react-native` |

## Device / platform
| Flutter | React Native |
| --- | --- |
| `permission_handler` | `expo-*` module permissions (per-feature) |
| `url_launcher` | `expo-linking` / `expo-web-browser` |
| `share_plus` | `expo-sharing` / RN `Share` |
| `package_info_plus` | `expo-constants` / `expo-application` |
| `device_info_plus` | `expo-device` |
| `connectivity_plus` | `expo-network` / `@react-native-community/netinfo` |
| `geolocator` | `expo-location` |
| `camera` | `expo-camera` |
| `haptic_feedback` | `expo-haptics` |

## i18n / forms / utils
| Flutter | React Native |
| --- | --- |
| `intl` / `flutter_localizations` (ARB) | `i18next` + `react-i18next` / `expo-localization` |
| `form_field_validator` | `zod` + `react-hook-form` |
| `collection` / `dartx` | `lodash-es` / native JS |
| `logger` | `console` / `pino` |
| `in_app_purchase` | `react-native-purchases` (RevenueCat) |

## When there's no equivalent
Native platform channels, method channels, and Flutter-engine-specific features have no direct RN
analog (and vice versa). Leave a `// PORT-TODO:` describing the native capability and the likely RN
approach (a config plugin / native module), and surface it in the port summary.
