# How to build URPC Health Reporter

HarmonyOS smart watch codelab that reads heart rate and step count with Sensor Service Kit, packs them into a timestamped snapshot and sends it to a remote `analyzeHealthSnapshot` function over URPC (Remote Communication Kit, EAT protocol). A dashboard requests the sensor permissions and shows live values; a send page previews the payload, calls the server, and can cancel the call; a settings page edits the server IP and port; a result page shows the status, trend score and recommendation. When the URPC call fails, a clearly labeled local fallback (`DemoHealthAnalysisService`) produces the result so the flow can still be tested. Not medical advice. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavPathStack` (`onReady` takes the stack from `NavDestinationContext`) |
| SDK | Target HarmonyOS 6.0.1(21), compatible 5.1.0(18) (`build-profile.json5`) |
| Kits | Remote Communication Kit (`urpc`), Sensor Service Kit (`sensor` `HEART_RATE`, `PEDOMETER`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit |
| Permissions | `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.ACTIVITY_MOTION` (both requested at runtime), `ohos.permission.INTERNET` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; route names `SendDataPage`, `ServerSettingsPage`, `TrendAnalysisPage` |
| `entry/src/main/ets/pages/HealthDashboardPage.ets` | Requests permissions, starts/stops sensors, pushes the send page |
| `entry/src/main/ets/pages/SendDataPage.ets`, `SendDataComponents.ets` | Payload preview, send via URPC, cancel, fallback, open result |
| `entry/src/main/ets/pages/ServerSettingsPage.ets` | Edit server IP and port |
| `entry/src/main/ets/pages/TrendAnalysisPage.ets` | Result; source label `URPC`, `URPC_FALLBACK` or `DEMO` |
| `entry/src/main/ets/service/UrpcClientService.ets` | Stub create (`urpcStubCreate`, client mode, protocol `eat`, 3 s timeout), call, cancel, destroy; Flowbuf request/response classes |
| `entry/src/main/ets/service/HealthSensorService.ets` | `sensor.on`/`off` for heart rate and pedometer at 1 s interval |
| `entry/src/main/ets/service/DemoHealthAnalysisService.ets` | Local scoring used as the fallback |
| `entry/src/main/ets/model/UrpcConfig.ets` | `UrpcConfigStore`: server IP placeholder and port 9000, in memory only |
| `entry/src/main/ets/model/HealthSnapshot.ets` | `{ timestamp, heartRate, steps }` |

## Before it runs

- Server IP: `UrpcConfigStore.serverIp` is the placeholder `xxx.xxx.x.xx`. Set a real IP there or in the settings page; the setting is not persisted and resets on restart.
- A URPC/EAT server must expose `analyzeHealthSnapshot` with request fields `heartRate` (INT32), `steps` (INT32), `timestamp` (INT64) and response fields `analysisStatus` (STRING), `trendScore` (INT32), `recommendation` (STRING). Field names and types must match on both sides. No server is included.
- Heart rate needs a real watch on the wrist; the emulator gives no sensor data. A heart rate of 0 blocks sending.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Stop sensor subscriptions (`HealthSensorService.stop`) and destroy the URPC stub when a page goes away; both pages already do it in `aboutToDisappear`.
- Keep the fallback result labeled as local; never present it as a server response.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
