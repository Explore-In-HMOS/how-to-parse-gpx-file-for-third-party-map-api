# How To Parse GPX File For Third Party Map API

HarmonyOS smart watch codelab with two parts: parsing GPX routes on the watch with `xml.XmlPullParser` (metadata name and description, `trkpt` latitude, longitude, elevation, time), and drawing them on a non-Map Kit map, a Leaflet + OpenStreetMap page in a `Web` component. A route list shows the bundled GPX files with distance, ascent and point count; the map page sends the points to the page with `runJavaScript("loadRoute(...)")` and can play the route back one point per second (`setProgress`), with stats and an elevation profile drawn in the page. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder; HTML/JS in `rawfile/map.html` |
| SDK | Target HarmonyOS 6.1.1(24), compatible 6.0.0(20) (`build-profile.json5`); hvigor model 6.1.1 |
| Kits | ArkTS (`xml`, `util`), ArkWeb (`@ohos.web.webview`), Basic Services Kit; raw files read with `context.resourceManager.getRawFileContent` |
| Permissions | `ohos.permission.INTERNET` |
| Web dependencies | Leaflet 1.9.4 from `unpkg.com`, tiles from `tile.openstreetmap.org` (loaded at run time, nothing vendored) |
| Tested on | Huawei Watch 5, Huawei Watch Ultimate 2, DevEco Studio emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Root `Navigation`, provides `NavPathStack`, pushes `RouteListPage` on start |
| `entry/src/main/ets/pages/RouteListPage.ets` | Parses every file in `gpxFiles`, computes distance and ascent, opens `MapPage` with the file name as param |
| `entry/src/main/ets/pages/MapPage.ets` | `Web` on `$rawfile('map.html')`, waits for both `onPageEnd` and the parsed GPX before `loadRoute`, playback timer |
| `entry/src/main/ets/util/GpxParser.ets` | `parse` (pull parser with tag, attribute and text callbacks) and `parseFromRawfile` |
| `entry/src/main/ets/model/RouteModels.ets` | `GpxPoint`, `GpxRoute`, `RouteItem` |
| `entry/src/main/ets/component/RouteCard.ets` | Route list card |
| `entry/src/main/resources/rawfile/map.html` | Leaflet map; JS entry points `loadRoute(points)`, `setProgress(idx)`, `updateCurrentLocation`, `updateStats`, `drawElevation` |
| `entry/src/main/resources/rawfile/testroute.gpx`, `sea-side.gpx` | Sample routes |

## Before it runs

- The watch needs internet access: Leaflet and the map tiles come from public CDNs, so the map stays blank offline.
- To add a route, put the `.gpx` file in `rawfile/` and its name in `gpxFiles` in `RouteListPage.ets`. The parser expects `metadata/name`, `metadata/desc` and `trk/trkseg/trkpt` with `lat`/`lon` attributes.

## How ArkTS and the page talk

- Data goes one way, ArkTS to JS, through `runJavaScript` with the points serialized as JSON; there is no `javaScriptProxy`. Keep the JS function names in `map.html` and `MapPage.ets` in sync.
- `tryLoadRoute` runs only when the page is loaded and the GPX is parsed, whichever comes last.
- The playback `setInterval` is cleared only by stop, reset or the end of the route, not when the page is popped.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (SDK 6.1.1(24)); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
