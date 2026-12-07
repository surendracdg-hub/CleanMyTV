# CleanMyTV

Phone app that debloats a Google TV / Android TV over Wi-Fi (ADB) and adds on-screen widgets with Apple-TV-style looks.

**Features**
- Debloat: scan, turn off ads/trackers/preinstalled apps (reversible, with Undo)
- TV look: 12 glass-style themes for the TV overlay
- Remote: D-pad, volume, home/back
- "Add to TV" widgets: India news ticker, local weather, RAM/ROM usage, network speed (green = online, red = offline)

## Get the APK (GitHub)
1. Create a GitHub repo and push this folder to `main`.
2. Open the **Actions** tab → *Build CleanMyTV APK* → wait ~5 min.
3. Download `CleanMyTV.apk` from the run's **Artifacts** (or push a tag like `v1.0` to get it under **Releases**).

## Use it
1. Install the APK on your phone (allow "install unknown apps").
2. TV: Settings → System → About → tap *Build* 7×, then Developer options → turn on **USB debugging**.
3. Phone + TV on same Wi-Fi. Open CleanMyTV → enter the TV's IP → **Connect** → press **Allow** on the TV.
4. Widgets tab → pick features → **Add to TV**.

## Local build
`gradle assembleDebug` (JDK 17 + Android SDK 34).
