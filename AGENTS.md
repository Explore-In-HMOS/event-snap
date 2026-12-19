# Event Snap

HarmonyOS smart watch app that lists nearby restaurants as "events". The user signs in with a Huawei ID (Account Kit); the app then gets the current location, runs a Map Kit nearby search for restaurants within 500 m and shows them as cards. An event page shows the place with a generated QR code (Scan Kit `generateBarcode`), a "Join Event" button that plays a haptic pattern from `rawfile/xxx.json`, and "Go to map", which draws a driving route from the current location to the place on a `MapComponent`. A Push Kit token is fetched at startup and only logged. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; `pages/LoginPage` is the start page, the other pages are `NavDestination`s in `router_map.json` |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`) |
| Kits | Account Kit (`authentication`, Huawei ID login), Map Kit (`site.nearbySearch`, `navi.getDrivingRoutes`, `MapComponent`), Location Kit (`geoLocationManager`), Scan Kit (`generateBarcode`), Push Kit (`pushService.getToken`), Sensor Service Kit (`vibrator` with a haptic file), ArkData (`preferences`), Image Kit |
| Permissions | `ohos.permission.VIBRATE`, `ohos.permission.INTERNET`, `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION` (both location permissions requested at runtime) |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Fetches the push token, loads `pages/LoginPage` |
| `entry/src/main/ets/pages/LoginPage.ets` | "Login With Huawei ID" button; on success pushes `Index` |
| `entry/src/main/ets/pages/Index.ets` | Location permission, current location (saved to Preferences), nearby restaurant cards |
| `entry/src/main/ets/pages/EventDetail.ets` | Place details, QR code, "Join Event" haptic, "Go to map" |
| `entry/src/main/ets/pages/MapPage.ets` | Map centred on the user, driving route polyline and two markers |
| `entry/src/main/ets/service/LocationService.ets` | `site.nearbySearch` for `RESTAURANT` and `TURKISH_RESTAURANT` POIs, radius 500 m |
| `entry/src/main/ets/utils/AccountKitUtils.ets`, `viewmodel/AccountViewModel.ets` | Huawei ID login and cancel authorization |
| `entry/src/main/ets/utils/LocationUtil.ets`, `Constants.ets` | Location permission check and request |
| `entry/src/main/ets/utils/NotificationKitUtils.ets` | Vibration from `rawfile/xxx.json` (despite the name, no Notification Kit) |
| `entry/src/main/ets/utils/PreferencesUtil.ets` | Stores `locationLatitude`, `locationLongitude` for the map page |
| `entry/src/main/resources/base/profile/router_map.json` | Routes `EventDetail`, `Index`, `MapPage` (builders `PageOneBuilder`, `PageTwoBuilder`, `PageThreeBuilder`) |
| `entry/src/main/resources/rawfile/schema.json` | Cloud DB style object schema; not read by the code |

## Before it runs

- `metadata` `client_id` in `entry/src/main/module.json5` and `bundleName` `com.hmosdemos.wearable.eventsnap` in `AppScope/app.json5` belong to the original AppGallery Connect project. Replace both with your own app, enable Account Kit, Map Kit and Push Kit for it, and sign with a profile from that project, or login, map and push fail.
- Map Kit and Account Kit need the signing certificate fingerprint registered in AppGallery Connect.
- Needs a real watch with location and network access and a signed-in Huawei ID.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (the README names 5.1.0.842).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use a manual profile from your AppGallery Connect project (automatic signing is not enough for Account Kit and Map Kit).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or AppGallery Connect credentials.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
