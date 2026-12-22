# VisaVista App

HarmonyOS smart watch app for comparing passports. A welcome screen leads to a round `ArcList` of 6 countries (Japan, Germany, United States, Canada, Turkey, China) with flags and checkboxes; picking one country opens its detail (passport rank, visa-free, visa-required and e-visa counts), picking two opens a side-by-side comparison. The figures are hard-coded sample data, not live rankings. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `routerMap` (`router_map.json`) |
| SDK | HarmonyOS 5.0.0(12), compatible only (no `targetSdkVersion` in `build-profile.json5`) |
| Kits | ArkUI (`ArcList`, `Checkbox`, `PromptAction` toasts), ArkTS (`JSON`), Ability Kit, Performance Analysis Kit, Core File Kit (backup ability only) |
| Permissions | None |
| Tested on | Huawei Watch 5, emulator |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/WelcomePage.ets` | Entry page (`loadContent('pages/WelcomePage')`), hosts `Navigation`; tap the passport image to continue |
| `pages/VisaPage.ets` | Country list with checkboxes (max 2), compare button routes to detail or comparison |
| `pages/VisaDetailPage.ets` | One country; reads its param by name `VisaDetailPage` in `onReady` |
| `pages/ComparisonPage.ets` | Two countries; expects `selectedCountries` as a JSON string in its param |
| `utils/MockDataList.ets` | `VISA_DATA`: the 6 `CountryVisaInfo` entries actually shown |
| `viewmodel/VisaDataViewModel.ets` | Returns `VISA_DATA` |
| `model/CountryVisaInfo.ets` | Country name, passport rank, visa-free / visa / e-visa counts, flag media name |
| `entry/src/main/resources/base/media/` | Flags referenced as `app.media.<mediaName>` (some, e.g. `iran`, `syria`, `switzerland`, are not in `VISA_DATA`) |
| `entry/src/main/resources/rawfile/visaData.json` | Older per-country data with notes; not read by the code |

## Gotchas

- `ComparisonPage` looks its param up with `getIndexByName('PlayerPage')`, so it never finds it and always shows its default pair (United States vs. Turkey). Use `'ComparisonPage'` when fixing.
- Pages fall back to hard-coded defaults when no param is found, which hides navigation bugs.
- A new country needs a `VISA_DATA` entry and a flag image whose file name matches `mediaName`.

## Build and run

1. Open the repository root in DevEco Studio 5.0 or later (API 12 SDK); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS` (file `LICENSE`).
