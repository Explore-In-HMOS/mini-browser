# Mini Browser

HarmonyOS smart watch web browser built on ArkWeb with a reader mode. It opens a bundled home page with suggested links, loads any typed address, and offers Back, Forward, Reload, Reader and Save in a collapsible bottom bar. Reader runs a JavaScript extractor in the page and shows title, byline and paragraphs in an `ArcList`; Save stores the extracted article in a persistent reading list that opens offline in Reader. History lists the session's back/forward entries, and Settings clears cookies, DOM storage, history, cache and stored HTTP auth credentials. The digital crown scrolls the page. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder in `Index.ets` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkWeb (`Web`, `webview.WebviewController`, `WebCookieManager`, `WebStorage`, `WebDataBase`), ArkUI (`ArcList`, `ArcScrollBar`, `onDigitalCrown`), ArkData (`preferences`), Ability Kit, Basic Services Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.INTERNET` |
| Bundle name | `com.hmosdemos.wearable.mini_browser` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Browser shell: top host pill, `Web` component, bottom action bar, menu and address overlays, `navDestination` map; intercepts `native://` links |
| `entry/src/main/resources/rawfile/home.html` | Start page; its links use the `native://<url>` scheme so `onLoadIntercept` loads them in the same view |
| `entry/src/main/ets/common/ReaderExtractor.ets` | `EXTRACT_JS` (article/main/body, up to 200 paragraphs of 25+ characters) and parsing of the result |
| `entry/src/main/ets/common/WebDataManager.ets` | Clear cookies, DOM storage, history, cache, HTTP auth credentials |
| `entry/src/main/ets/model/ReadingListStore.ets` | Reading list in preferences store `glance_reader_store`, key `reading_list` (JSON array) |
| `entry/src/main/ets/model/BrowserSession.ets` | Shared `WebviewController` and a pending reader request for subpages |
| `entry/src/main/ets/model/ReaderContent.ets`, `Types.ets` | Current article holder; `ArticleContent`, `ReadingItem` |
| `entry/src/main/ets/views/` | `ReaderPage`, `ReadingListPage` (swipe to delete), `HistoryPage`, `SettingsPage` |
| `screenshots/` | README images and GIF |

## How browsing works

- Typed addresses without `://` get `https://` prepended (`normalizeUrl`).
- Reader and Save both call `ReaderExtractor.extract` on the live page; saved items carry the full paragraphs, so the reading list works without a network.
- A reading list item without saved text sets `BrowserSession.requestReader` and loads its URL; `onPageEnd` consumes the request and opens Reader.
- "Clear web database" only deletes HTTP auth credentials (`WebDataBase.deleteHttpAuthCredentials`).

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch with internet access. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs. The Medium URLs in `home.html` contain `harmonyos-next`; they are third-party links and stay as they are.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
