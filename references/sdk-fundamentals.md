# Light SDK fundamentals

Verified at SDK **v0.2.7** (Nov 2026) unless noted. Re-check at the tag you pin: these lists
change between releases, and a user's LightOS may differ slightly from the SDK.

SDK repo: `github.com/lightphone/light-sdk`. Docs live in its `docs/` folder; read them at
your tag (`git -C <worktree> show <tag>:docs/...`).

## Modules

| Module | What it is |
|---|---|
| `:tool` | The scaffold your tool replaces. Compiles to the APK. |
| `:sdk:client` | Library compiled into every tool; talks to LightOS. `LightScreen`, `LightViewModel`, audio, connectivity, push, notifications, Tool Manager bridge. |
| `:sdk:ui` | Compose UI kit: `LightTopBar`, `LightBottomBar`, `LightBarButton`, `LightText`, `LightTextField`, `LightTextInputEditor`, `LightScrollView`, `LightProgressBar`/`LightTouchableProgressBar`, `LightIcons`, modals, code scanner, NFC reader. |
| `:plugin` | Gradle plugin that polices dependencies, plugins, KSP processors and `lighttool.toml`. |
| `:lint-rules` | Bans Android APIs the SDK doesn't support yet. |
| `:sdk:server`, `:sdk:emulator` | The LightOS side, and a small emulator app wrapping it. |
| `examples/` | `audio-demo`, `ui-demo`, `tool-manager-demo`, `weather`, `authenticator`. Read the closest one before writing a screen. |
| `builder/` | The container Light uses to build submitted tools from a public commit. |

## App structure

- Each screen is a `LightScreen<Result, VM>` (or `SimpleLightScreen<Result>`) with a
  `LightViewModel`. Move between screens with `navigateTo { MyScreen(it) }` and `goBack`.
  LightOS draws the back button; override `onBackPressed` in the view model if needed.
- One screen is annotated `@InitialScreen`. It can act as a router (e.g. go to Setup or
  Library depending on stored state).
- An `@EntryPoint object : LightEntryPoint` runs at boot; it is where Tool Manager
  integration is declared.
- Android is reached only through screen/activity APIs: `dataStore`, `filesDir`,
  `DefaultLightAudio(activity)`, `LightConnectivity`, `navigateTo`, `goBack`.

## What a tool can't do

Lint and the plugin fail the build on these (see `plugin/.../LightSdkPlugin.kt` and `lint-rules/`):

- `LocalContext`, `LocalView`, `LocalActivity`, `LocalLifecycleOwner`.
- Casting to `Activity`, `Context`, `Application`, `Service`, etc.
- `startActivity`, `startService`, `bindService`, `registerReceiver`, `getSystemService`.
- Importing `android.app.*`, `android.content.Context`/`Intent`, `androidx.activity.*`.
- Reflection (`.javaClass`, `Class.forName`, `::class.java` outside `viewModelClass`).

Consequences seen so far:
- **No Bluetooth or system settings.** No Bluetooth permission, no `LightServiceMethod` for it,
  and `getSystemService`/`startActivity` are banned (verified v0.2.3).
- **No launching other apps** (Spotify, a browser) or receiving their broadcasts. So no OAuth
  redirect or deep link into the tool: sign-in has to happen in a computer browser (through a
  companion server, or a device-code flow if the service offers one), with the result reaching
  the phone by pairing or by typing a code.
- **No Android Keystore** confirmed usable; light-audible stored its token in private DataStore
  as an accepted risk.

## Background jobs: `LightWork` (verified v0.4.4, 2026-12-14)

Raw WorkManager needs a `Context` (banned). Use the SDK wrapper in
`sdk/client/.../LightWork.kt` (example: `examples/tool-manager-demo`):

- `@LightJob("key") val job: LightJobHandler = { ctx, input -> … LightJobResult.Success(...) }`
  must be a top-level `val`. KSP registers it, so KSP must be set up.
- `LightWork.enqueue(lightContext, "key", inputData)`, `enqueuePeriodic` (15-minute minimum),
  `cancel`, `observe`/`getState`/`awaitCompletion`. Return `Retry` for WorkManager's backoff.
- The handler's `SealedLightContext` has `dataStore`, `filesDir`, `connectivity`,
  `notifications`, `media`, `contacts`.
- **No constraints** (no "network connected"): the job runs at once, so check connectivity
  yourself. **`ExistingWorkPolicy.REPLACE`**: enqueueing the same key cancels a running
  instance, so jobs must be safe to interrupt and re-run (idempotent, drain a queue).

## Push and notifications (verified v0.4.4 on the LP3, 2026-12-25, light-git-pipeline)

A server can wake a sideloaded tool, even on a locked phone, within seconds. How:

- Override `enablePushNotifications = true` on the `@EntryPoint`. The endpoint URL arrives in
  `onToolCreate(serverData)` as `pushCredentials.pushEndpoint`; send it to your server.
- **No endpoint? Restart the phone.** The SDK registers only when the tool's process starts. On one LP3
  none came for about 10 hours after installing, then it arrived right after a restart.
- The server sends an HTTPS `POST` to that URL with a `TTL` header, an empty body and **no
  `Content-Type`**. No VAPID or encryption. With a `Content-Type` the gateway was reported to answer 204
  and drop the push, and every payload to arrive as `{}` (light-sdk #243), so treat a push as "go and
  fetch". A 2xx only means the gateway took it.
- `onPushNotification` gets no context (light-sdk #420). Keep the `SealedLightContext` from the last
  `@LightJob` (the application's; a screen's would leak the activity). In a process the push itself
  started there is none, so keep an `enqueuePeriodic` check as a fallback.
- `lightContext.notifications.post(title, text)` needs `POST_NOTIFICATIONS`, asked for with
  `rememberPermissionRequestLauncher`; the LP3 granted it to a tool installed through the Tool Manager.
  One slot per tool, and no tap target. The `alerts` capability is the loud version: it wakes the
  screen and brings the tool back until dismissed.
- An AVD without LightOS can't register for push. The connector's receiver is exported, so a broadcast of
  `org.unifiedpush.android.connector.MESSAGE` with the `token` from the tool's `unifiedpush-connector`
  database and a `bytesMessage` byte array simulates one (needs root and a small `app_process` program,
  since `am` can't send byte arrays).

## Allow-lists (`tool/lighttool.toml` and dependencies)

- **Permissions:** only those in `LightToolPolicy.ALLOWED_PERMISSIONS`
  (`plugin/src/main/kotlin/com/thelightphone/plugin/LightToolMetadata.kt`). Full list at
  **v0.4.4** (verified 2026-12-13): INTERNET, ACCESS_NETWORK_STATE, WAKE_LOCK, VIBRATE,
  POST_NOTIFICATIONS, CAMERA, RECORD_AUDIO, READ_MEDIA_AUDIO/IMAGES/VIDEO, READ_CONTACTS,
  ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION, NFC. A permission a capability generates
  (e.g. FOREGROUND_SERVICE) is rejected if listed by hand; the error names the capability.
- **Capabilities** (verified v0.4.4): `detached-audio` (background playback; owns the
  foreground-service permissions, don't list them yourself), `audio-dash` (media3 DASH),
  `tool-manager-provider` (transfer files via the browser Tool Manager), `cleartext-http`
  (plain HTTP, e.g. home servers), `alerts` (scheduled alerts that wake the device and bring
  the tool forward; generates USE_EXACT_ALARM, POST_NOTIFICATIONS, RECEIVE_BOOT_COMPLETED).
- **Dependencies:** `plugin/src/main/resources/com/thelightphone/plugin/allowed-dependencies.txt`
  (it moved there by v0.2.12; it was `plugin/src/main/resources/allowed-dependencies.txt` at v0.2.7).
  The file lists group or artifact coordinates without versions. Still present at v0.4.4
  (verified 2026-12-13): `androidx.datastore`, `com.squareup.okhttp3:okhttp`, `io.ktor`,
  `org.jetbrains.kotlinx:kotlinx-serialization`, `androidx.work`. At v0.2.7: Compose,
  coroutines, lifecycle, DataStore, OkHttp, Ktor, kotlinx-serialization/io/datetime, Room, WorkManager,
  media3, BouncyCastle, ZXing, UnifiedPush and a few app-specific libraries. Exact versions only;
  no dynamic or snapshot versions.
- **The allow-list applies to tests too.** `okhttp3:mockwebserver` is not allowed; use the JDK's
  `com.sun.net.httpserver.HttpServer` or a fake OkHttp `Interceptor`.
- Light accepts requests to add stable, open-source libraries (PR to the SDK).
- **Native libraries** (verified v0.2.12, 2026-11-29, from light-spotify research): Light's signing
  service signs an APK only if every `lib/**.so` matches, byte for byte, a `jni/**.so` from an
  allow-listed AAR (`builder/README.md`, "Native libraries"). So a tool's own native code (e.g.
  a Rust library via JNI) can never be Light-signed or submitted. Lint doesn't ban
  `System.loadLibrary`, so a personal sideloaded build may work, but no build has proven it yet.

## Releases since v0.2.12 (checked 2026-12-10, latest v0.4.2; v0.4.4 checked 2026-12-13)

v0.4.3 and v0.4.4 (both 2026-12-11) change nothing under `plugin/` or `lint-rules/` relative
to v0.4.2, so the permission, capability, dependency and lint rules above hold at v0.4.4.

`git diff v0.2.12 v0.4.2`: UI kit (`LightTextField`, `LightTextInputEditor`, `LightTopBar`,
`LightBarButton`), `LightScreen`, `lightContext.dataStore` and the dependency allow-list are
unchanged. v0.3.0–v0.4.x add tool trust/approval: approval is per package + signer (every
Light-built build of an approved tool), a bundle can *purge* a community tool, and installed tools
keep SDK access across stricter filters. The developer-signer exception (uploaded Developer Key)
still lets sideloaded debug builds install. The tool template changed only in formatting.

## Install filter levels (verified v0.2.12)

`docs/tool_signing/install_policy.md`: `ExcludeAllApks`, `AllowLightApprovedApks`,
`AllowLightSignedApks`, `AllowAllApks` ("anything, without checking"). Separately, an APK signed
with a key whose SHA-256 fingerprint you upload under Tool Manager → Developer Keys installs as if
Light had approved it. Whether LightOS *launches* a non-tool APK (e.g. a stock Android app)
installed under `AllowAllApks` has not been tested.

## `lighttool.toml`

```toml
[tool]
id = "com.yourname.toolname"      # can't be changed after submission; com.lightphone.* reserved
label = "Name on the phone"
versionCode = 1                    # raise it for every install over an existing build
versionName = "0.1.0"              # strict semver
permissions = ["android.permission.INTERNET", "android.permission.ACCESS_NETWORK_STATE"]
capabilities = ["detached-audio"]
orientation = "portrait"
serverPackage = "com.lightos"      # emulator: "com.thelightphone.sdk.emulator" + -DlightSdk.allowAltServerPackage=true
```

## Audio (`detached-audio`)

Only needed when the tool plays audio itself. A tool that only remote-controls playback
elsewhere (e.g. through a web API) needs just INTERNET, and no `detached-audio`.

Read `docs/design_decisions/detached_audio.md` at your tag. Patterns that worked:

- One detached player handle per process. Hold it in a process-wide session object, not in a
  screen's view model, so playback and position reports continue after the screen closes.
- Release the handle (without `stop()`) when paused and no player screen is attached; the SDK's
  15-minute idle rule then stops the service.
- On reopen, `awaitReady()` and reuse the live queue instead of replacing it.
- Give each media item a stable `id` so the media cache survives URL changes.
- `LightAudioPlayer.speed` works for detached playback.
- The player can't see HTTP status codes; treat the first `Source` error on a streamed item as
  "maybe the URL expired" and refresh it once before backing off.

## Testability

`LightAudioPlayer` is final with an internal constructor, and screens need an activity. Put
small interfaces in front of them (`Playback`, `ServerApi`, `ToolStore`) and test view models
and logic on the JVM with fakes. A process-wide `AppGraph` built lazily from the first screen's
`dataStore`/`filesDir` wires the real implementations.

## Submission (optional)

Light builds submitted tools from a **public** GitHub repo at a given ref, using the files listed
in `docs/repo/README.md#required-files` (root `gradle.properties`, `tool/lighttool.toml`,
`tool/build.gradle.kts`, `tool/src/main/`). Review `TOOL_GUIDELINES.md`: open source, no
tracking or ads, intentional use (no infinite feeds), LightOS design, trustworthy external
dependencies, and possible rejection over third-party terms. A tool that needs private server
code should keep that server in a separate repo.
