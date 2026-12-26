# Build, emulator and sideload

Verified at SDK **v0.2.7** on macOS, on a production LP3 (Nov 2026).

## Prerequisites

- A clone of the SDK: `git clone https://github.com/lightphone/light-sdk ~/workspace/light-sdk`
  (the scripts' default `LIGHT_SDK_DIR`).
- JDK 17 (`/usr/libexec/java_home -v 17` must find it), Android Studio or the Android SDK at
  `~/Library/Android/sdk`, and `adb` for the emulator.
- Latest SDK tag:
  `git -C ~/workspace/light-sdk fetch --tags && git -C ~/workspace/light-sdk tag --sort=-v:refname | head -1`.
  Start new tools on the newest tag; the scripts default to the last verified one (v0.2.7).

## New tool in five steps

From the new repo's root (`<repo>`), with the playbook at `~/workspace/light-phone-playbook`:

```bash
mkdir -p tool/scripts
cp ~/workspace/light-phone-playbook/scripts/gradlew-sdk tool/
cp ~/workspace/light-phone-playbook/scripts/sdk-worktree.sh ~/workspace/light-phone-playbook/scripts/save-device-key.sh tool/scripts/
```

1. In `tool/gradlew-sdk` and `tool/scripts/sdk-worktree.sh`, replace `CHANGE_ME` with the tool's
   short name and set `TAG` if newer. Layout matters: `gradlew-sdk` sits in `tool/` and calls
   `scripts/sdk-worktree.sh`, which finds the repo two folders up.
2. Run `tool/scripts/sdk-worktree.sh` to create the worktree.
3. Copy the SDK's starter tool: `git -C <worktree> show <tag>:tool/build.gradle.kts > tool/build.gradle.kts`,
   and `cp <worktree>/tool/lighttool.toml tool/`, `cp -R <worktree>/tool/src tool/`.
   Rename the package and `HomeScreen` as needed, set `id`/`label` in `lighttool.toml`.
4. Apply the `build.gradle.kts` essentials below, add a smoke test under `tool/src/test/kotlin/`.
5. `tool/gradlew-sdk :tool:testDebugUnitTest :tool:assembleDebug`.

## Build layout: your repo + a pinned SDK worktree

Your tool lives in its own repo (`<repo>/tool/`). It is built inside a git worktree of the SDK
detached at a release tag, whose `settings.gradle.kts` points `:tool` at your folder:

```kotlin
project(":tool").projectDir = file("<repo>/tool")
```

- Pin a **tag**, not `main`; every SDK merge to `main` cuts a tag.
- Never modify the user's main `light-sdk` checkout. Only `git fetch --tags` and
  `git worktree add` touch it.
- One worktree per tag can be shared by several tools only if they don't both claim `:tool`.
  Use one worktree per tool and tag (e.g. `light-sdk-v0.2.7-spotify`) to be safe.

Scripts (in the playbook's `scripts/`; where each goes in a tool repo):

- `sdk-worktree.sh` → `tool/scripts/`: creates the worktree and appends the `projectDir` line
  (idempotent; refuses a worktree already pointed at another tool).
- `gradlew-sdk` → `tool/`: runs the worktree's Gradle with JDK 17, `ANDROID_HOME`, and
  `-DlightSdk.toolOnly=true`. Always build through it.
- `save-device-key.sh` → `tool/scripts/` (or run the playbook copy directly; the key is per
  phone): saves the phone's Tool Manager key for `uploadTool`.

## Sharing code between tools as a module

Built and tested at v0.4.4 and v0.4.7 (2026-12-24, light-text-editor):

- Put the shared code in its own repo as an Android library and add it next to the `:tool` line in the
  worktree's `settings.gradle.kts`: `include(":name"); project(":name").projectDir = file("...")`. The
  tool then uses `implementation(project(":name"))`. The plugin's dependency check skips project
  modules.
- The library can't apply the `light-sdk` plugin: it bans `namespace =`, which a library needs.
- **Nothing scans the library for banned APIs**, even with `lintChecks(project(":lint-rules"))`:
  `LocalContext` and `startActivity` in it passed. Call `LightSdkPlugin.findSourceLineViolations` from
  a test instead (`testImplementation("${property("sdkGroup")}:plugin")` and `gradleApi()`).
- Set its `layout.buildDirectory` inside the including worktree, or two tools building at once share
  one output folder.
- Light's build server only takes files under `tool/`, so a submitted tool needs the code copied in.

## `tool/build.gradle.kts` essentials

Start from `git -C <worktree> show <tag>:tool/build.gradle.kts`, then:

- Keep the `ksp` plugin. The SDK registers its KSP processor only when KSP is applied, and it
  generates `LightSdkRegistry`; without it the app crashes on launch with `ClassNotFoundException`.
- Resolve the dev signing key from the SDK root: `rootProject.file("sdk/keys/lightsdk-dev.jks")`.
  The v0.4.2 template writes `file("../sdk/keys/lightsdk-dev.jks")`, which only works when `tool/`
  sits inside the worktree; replace it.
- Don't set `namespace`/`applicationId` in the script: the SDK plugin derives them from the toml
  `id` and rejects them in `build.gradle.kts` (verified v0.4.2, light-time-cost).
  (store/key password `android`, alias `lightsdk-dev`).
- Copy the SDK template's `UploadToolTask` and `uploadTool` registration into your file. Your
  file replaces the template's, so the task has to come with it. Re-copy when upgrading the tag.

## Commands

```bash
tool/gradlew-sdk :tool:testDebugUnitTest
tool/gradlew-sdk :tool:assembleDebug      # also runs the lint and allow-list checks
```

The APK lands in `tool/build/outputs/apk/debug/`.

Gotchas:
- JDK 17. The Android Gradle jlink transform fails on newer JDKs (it failed on 26).
- `serverPackage` is validated at configuration time. With the emulator value, the flag
  `-DlightSdk.allowAltServerPackage=true` is needed on **every** command, tests included. With
  `com.lightos` (the phone), leave the flag out.
- Don't put `:tool:clean` in the same command as a build. The plugin writes
  `tool/build/generated/light-sdk/AndroidManifest.xml` before `clean` runs, `clean` deletes it, and
  `processDebugMainManifest` fails with "file doesn't exist". Run the build again without `clean`
  (v0.4.2, 2026-12-26, light-time-cost).
- Changing `id` makes a separate tool: the phone keeps the old one beside it, and saved data isn't
  carried over. Settle the id early (LP3, 2026-12-26, light-time-cost).

## Emulator

Setup: SDK `docs/system_app` (LightOS emulator installed as a privileged system app;
AVD 1080×1240, API 34, no Google Play). Then:

- Set `serverPackage = "com.thelightphone.sdk.emulator"` and pass
  `-DlightSdk.allowAltServerPackage=true`. Switch back before building for the phone.
- Start it with a writable system partition (every boot, or the LightOS system app is invisible)
  and working DNS (or networking silently fails):
  `~/Library/Android/sdk/emulator/emulator -avd <name> -writable-system -dns-server 8.8.8.8,1.1.1.1`
- Before installing a tool, check LightOS is there: `adb shell pm path com.thelightphone.sdk.emulator`
  must print a `/system/priv-app/LightOSEmulator` path. An AVD without it (found 2026-12-10,
  light-time-cost) needs the one-time `docs/system_app` setup: AOSP platform key, build
  `:sdk:emulator`, `adb root && adb remount`, push to priv-app, reboot.
- If `adb shell` answers `error: closed` after a snapshot boot, cold-boot with `-no-snapshot-load`.
- Stop an Android Studio–launched emulator from Studio, not with `kill`.
- Type into fields with `adb shell input text '...'`. It doesn't reach Light's on-screen keyboard
  (`editText`); tap its keys with `adb shell input tap x y` (SDK v0.4.4, 2026-12-19,
  light-git-inbox).
- For a quick look at a screen, an AVD without LightOS is enough: a phone build (`com.lightos`)
  installs and opens from adb, logging only that the service isn't found. Anything that needs
  LightOS won't work (SDK v0.4.4, 2026-12-19, light-git-inbox).
- To leave a shared AVD unchanged, boot it with `-read-only -no-snapshot -port 5584` and pass
  `-s emulator-5584` to every adb command.
- Installing a new build closes the running tool.
- `tool/gradlew-sdk :tool:installDebug -DlightSdk.allowAltServerPackage=true` installs it.

## Sideload to a real Light Phone

Follows SDK `docs/sideloading` ("Installing from your dev environment").

One-time:
1. `serverPackage = "com.lightos"`.
2. Turn on developer mode at dashboard.thelightphone.com (Settings → Account → Developer Account).
3. Connect the phone to the computer: a **USB cable** (verified, see "Connection" below) or the
   same Wi-Fi. Start the Tool Manager on the phone, open its URL (including the `#code`) in a
   browser, choose **Developer**.
4. Under **Developer Keys**, upload `<worktree>/docs/sideloading/light_debug_signing_key.txt`
   (fingerprint of the SDK dev key that signs debug builds).
5. Save the Tool Manager key: in that browser tab's DevTools console run
   `copy(sessionStorage.getItem("apiKey"))`, then run `save-device-key.sh` and paste.
   Never print or log the key. The key belongs to the phone, not the tool, so every tool can
   share `~/.config/light-phone/device-token.txt` (light-audible's own copy of the script still
   writes to `~/.config/light-audible/`).

Each build (Tool Manager open, phone screen on, or it stops listening):

```bash
tool/gradlew-sdk :tool:uploadTool -Pdevice.ip=<phone IP> -Pdevice.token="$(cat ~/.config/light-phone/device-token.txt)"
```

**Newer Tool Manager address (seen 2026-12-10, LP3, light-time-cost):** the phone may show
`http://lightphone-XXXX.local:54448/#` instead of a `*.my.local-ip.co` URL. Then the signed
`/api/` is served over plain HTTP on 54448 (54449 is closed), and the template `UploadToolTask`,
which hardcodes `https://<ip-dashes>.my.local-ip.co:<port>`, fails with `ConnectException`. Add a
`device.url` property that overrides the base URL (light-time-cost's `tool/build.gradle.kts` has
it) and run `:tool:uploadTool -Pdevice.url=http://lightphone-XXXX.local:54448 -Pdevice.token=…`.
The `#` in that URL is empty, so take the key from DevTools as usual. SDK v0.4.4's template
`tool/build.gradle.kts` already has `device.url` (light-git-inbox, 2026-12-16).

**Connection: USB cable, not Wi-Fi (verified 2026-12-16, LP3, light-git-inbox).** With the phone
plugged in, it appears on the Mac as a USB network adapter (e.g. `en6`) with a self-assigned
169.254.x.x address, and `lightphone-XXXX.local` resolves to the phone's 169.254.x.x address on
that interface, not on Wi-Fi (`en0`). The upload is plain HTTP over that cable link: no adb and
no Android debugging on the phone. To check: `dscacheutil -q host -a name lightphone-XXXX.local`,
then `route -n get <that ip>` names the interface.

Working command (light-git-inbox, 2026-12-16; the IPv4 flag stops Java stalling on IPv6 first):

```bash
JAVA_TOOL_OPTIONS=-Djava.net.preferIPv4Stack=true tool/gradlew-sdk :tool:uploadTool \
  -Pdevice.url=http://lightphone-XXXX.local:54448 \
  -Pdevice.token="$(cat ~/.config/light-phone/device-token.txt)"
```

**What `uploadTool` does** (SDK v0.4.4 template `tool/build.gradle.kts`):
1. Builds the debug APK (`assembleDebug`, which runs the allow-list and lint checks).
2. `GET /api/data/developer/toolMeta`: lists installed tools with `lastUpdateMillis`.
3. Uploads to `/api/upload/developer/apkInbox/<package>.apk`.
4. `/api/notify/developer/apkInbox/<package>.apk`: tells the Tool Manager to install it.
5. Polls `toolMeta` until the tool's `lastUpdateMillis` changes, then prints "installed/updated".
Every `/api/` request carries `X-Tm-Timestamp` and `X-Tm-Signature` (HMAC-SHA256 of
`method\npath\ntimestamp` with the hex device key). The key itself is never sent.

The phone IP is in the Tool Manager URL the phone shows (written with dashes in a
`*.my.local-ip.co` host, e.g. `192-168-1-42`), or in the phone's Wi-Fi details.

It builds, uploads, and waits until the phone reports the tool installed. Options:
`-Pdevice.port=` (54449), `-Pdevice.timeoutSeconds=` (60).

Troubleshooting:
- **HTTP 401:** the key changes whenever the Tool Manager restarts. Save it again.
- The SDK docs' alternative (an `openssl rand -hex 32` key under **Authentication**) was
  rejected with 401 on a production LP3 in Nov 2026. Use the browser key.
- **Refused install:** raise `versionCode`; the phone refuses a lower one. An equal one
  installs (0.1.1 to 0.2.0, both code 2, LP3, 2026-12-23, light-time-cost).
- The task signs requests with HMAC over `method\npath\ntimestamp` using the hex key; it is
  not a bearer token, so a non-hex key fails.
- Emulator upload: `adb forward tcp:54449 tcp:54449` and omit `device.ip`.
- **401 right after pairing (verified 2026-12-17, LP3, molly-light):** opening the Tool Manager
  in a new browser tab asks for the code shown on the phone ("Enter the code shown on your
  Light Phone"); pairing issues a new key, so save it again before uploading.
- **Browser automation can't upload files to the Tool Manager** (2026-12-17): its web UI is
  drawn on a canvas, so there is no file input to target, and "upload file" opens the OS file
  picker. Developer Keys files have to be picked by hand.

**Uploading an APK not built with the SDK** (verified 2026-12-17, LP3, molly-light, a 212 MB
release APK signed with its own key): `uploadTool` can send any signed APK. Copy
`UploadToolTask` unchanged into a script such as `gradle/light-upload.gradle.kts`, applied
from the root `build.gradle.kts`, and register it without `dependsOn("assembleDebug")`, with
`apkDir` set to a folder holding exactly that one APK and `packageName` set by hand. In a
project with the configuration cache on, add `notCompatibleWithConfigurationCache(...)` to the
registration: a task class declared in an applied script can't be cached, and the build
reports a failure after a successful upload. The 212 MB upload and install took about 20 s
over the cable.

**Developer Keys vs the phone's filter level** (2026-12-17, LP3, molly-light): that phone
installed an APK whose signing-key fingerprint was not under Developer Keys, so its filter
level allowed any APK. Don't take an install without a Developer Key as proof the key isn't
needed on another phone or setting; upload the fingerprint anyway (one `.txt` per key, each
holding the 64-hex SHA-256 from `apksigner verify --print-certs`). Keys sit side by side;
adding one doesn't replace `light_debug_signing_key.txt`.

## Device checklist

Keep one in the tool's README and tick items off on the real phone. Start from:

- Each screen renders and fits (no clipped or truncated text, nothing drawn over the top bar).
- Every disabled, loading, offline and error state.
- Background: lock screen, leaving the tool while it works, reopening it.
- Offline for more than 15 minutes with the tool closed, then back online.
- Sign-in expiry and re-pairing (if there is a server).
- Install over an older build (raise `versionCode`).

## Renaming a tool's folder

Checked 2026-12-23 (light-git-pipeline). Two things store the old absolute path:
- The SDK worktree's `settings.gradle.kts` (the `:tool` `projectDir` line). `gradlew-sdk` refuses
  to build until it is changed.
- A server's `.venv`: `uv run pytest` fails with "Failed to spawn". Delete it and run `uv sync`.

## Upgrading the SDK tag

1. Change the tag and worktree name in `sdk-worktree.sh` and `gradlew-sdk`.
2. Run `sdk-worktree.sh`, diff your `build.gradle.kts` against the new tag's template
   (especially `UploadToolTask`), re-check the allow-lists, run tests and `assembleDebug`.
3. Update the SDK version in the tool's README and in this playbook if anything changed.
