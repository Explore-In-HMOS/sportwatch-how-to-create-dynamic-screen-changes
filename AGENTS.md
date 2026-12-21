# How to Create Dynamic Screen Changes With Vibration as Optional

SportWatch codelab that switches between screens inside one page, shown as a fake phone call. The incoming call screen vibrates every 2 seconds; accepting opens a call screen with a timer, and declining or ending the call shows a final screen and closes the app after 3 seconds. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, `apiType: "faMode"`). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | compatible 5.1.0(18), no target set (`build-profile.json5`) |
| System modules | `@system.vibrator` (`vibrate`), `@system.app` (`terminate`) |
| Permissions | None declared, although the code uses the vibrator (see Before it runs) |
| Tested on | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (supported devices listed in the README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list, permissions |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Screen state, call timer, vibration |
| `entry/src/main/js/MainAbility/pages/index/index.hml`, `index.css` | The four screens as `if` blocks; the caller name and number are hard-coded here |
| `entry/src/main/js/MainAbility/common/` | Call button icons (`avatar.png` is not used) |

## Before it runs

- `config.json` has no `reqPermissions`. Vibration needs `ohos.permission.VIBRATE`; add it there if the watch does not vibrate.

## How the screens change

| `currentScreen` | Shown when | Next |
|---|---|---|
| `incoming` | App start, vibration running | `accept` or `decline` |
| `accept` | Call accepted, timer running | `end` |
| `decline` | Call declined | App closes after 3 s |
| `end` | Call ended, final time shown | App closes after 3 s |

- There is no router: only `currentScreen` decides which `if` block is rendered.
- The microphone and speaker buttons have no click handler.
- There is no `onDestroy`, so the intervals are only cleared by the buttons.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Screen changes can be checked in the Previewer or on the emulator. Vibration needs a physical SportWatch.
3. `signingConfigs` in `build-profile.json5` is empty. Configure signing locally before installing on a watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
4. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools. The repo has no automated tests.

## Conventions

- Lite JS only: `@system.*` modules, no `@kit.*` or `@ohos.*` imports, no ArkUI components.
- Stop the vibration and timer intervals before switching screens.
- Use placeholder names and phone numbers in the sample data.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and the bundle name as they are: they are identifiers.
- Write "HarmonyOS" with no suffix or other spelling.
- The first line of `README.md` is the catalog index note; keep it first.
- How-to titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
