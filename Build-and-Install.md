# Build and Install

The build-and-install subsystem is the back half of the pipeline: it takes the staged web-extension payload produced by the [[Conversion Pipeline]], wraps it in an Xcode project via Apple's own packager, builds and signs a real macOS/iOS host app + Safari extension (`.appex`), then moves it into place and registers it with Safari. Everything lives under `src/build/`:

| File | Responsibility |
|------|----------------|
| `src/build/packager.ts` | Xcode project generation, bundle-id patching, native-messaging codegen, build, and **built-bundle verification** |
| `src/build/installer.ts` | Move-to-`~/Applications`, LaunchServices registration, Safari toggle/restart, uninstall, legacy broker LaunchAgent cleanup |
| `src/build/verify.ts` | `--verify`: read `pluginkit` to confirm the extension is registered **and** enabled; `verifySigning`: read the built `.appex`'s signature back with `codesign -dvv` on every run that asked for a team (plain `--install` counts) |
| `src/build/ios-device.ts` | `--platforms ios --install`: read the paired devices and their lock state from `devicectl`, pick the device, install with `devicectl device install app`, and check it landed for `--verify` ([iPhone and iPad](#iphone-and-ipad)) |
| `src/build/tempload.ts` | `--temp-load`: stage-only path for Safari 18's "Add Temporary Extension…" |
| `src/build/xcproj.ts` | Reads and edits the generated project in either format, the `project.pbxproj` plist or Xcode 27's JSON `project.xcproj` ([Two project formats](#two-project-formats)) |
| `src/build/appicon.ts` | Icon Composer `AppIcon.icon` so the app icon follows the system appearance ([App icon](#app-icon-follows-the-system-appearance)) |
| `src/build/developer-files.ts` | `ViaductNativeHooks.swift`, and carrying the developer's files and their targets into the project a re-run regenerates ([Your own native code](#your-own-native-code)) |
| `src/build/archive.ts` | `--archive` / `--export` / `--upload`: release `.xcarchive`, `xcodebuild -exportArchive`, App Store Connect upload ([Distribution](#distribution-archive-export-upload)) |

---

## Requirements

### Installing viaduct

Viaduct needs macOS and Node 18.11 or later (`4cee6e2`):

```bash
npm install -g @wodiom/viaduct
viaduct <input> [options]
```

Every flag is on [[CLI Reference]]. The Viaduct Mac app runs the same command.

The package ships compiled JavaScript only. The build copies just the `*.js` files of `src/runtime` into `dist/runtime`, so `shim.ts`, `oauth-bridge.ts` and `debug-logs.ts` sources stay out of the tarball, and `test/package.test.js` checks that every runtime and template asset the converter loads is packed (`24d17a3`).

Coming from viaduct 2.x (`@magicelk235/viaduct`) or aqueduct (`@magicelk235/aqueduct`), uninstall that package first; the Safari inputs, flags and output are unchanged. Firefox conversion moved to [lavaduct](https://github.com/Wodiom/Lavaduct) (`npm install -g @wodiom/lavaduct`).

### Xcode

Packaging needs a **full Xcode install, not just the Command Line Tools**. Both `xcrun safari-web-extension-packager` and `xcodebuild` ship inside Xcode.app; a bare CLT install has neither.

`viaduct --doctor` checks the toolchain before you commit to a build (`doctor()` in `src/cli.ts`). It probes each dependency and prints a fix hint on failure:

- `xcrun` → "Install Xcode command line tools."
- `safari-web-extension-packager` → resolved via `xcrun --find`; "Requires a full Xcode install (not just CLT)."
- `xcodebuild` → "Requires full Xcode."
- `plutil`, `ditto`, `osascript`, `lsregister` → part of macOS; `pluginkit` is checked with no hint.
- `devicectl` (`xcrun devicectl --version`), then the paired iPhones and iPads with their model, OS version, UDID, and whether each is reachable and unlocked. Only installing on a device needs these, so a missing `devicectl` (Xcode before 15) is a warning and never changes the exit code.

`lsregister` is not on `PATH`; its absolute location is pinned in `installer.ts` as `LSREGISTER` (`/System/Library/Frameworks/CoreServices.framework/…/Support/lsregister`).

---

## Packaging

`runPackager()` (`packager.ts`) shells out to Apple's packager with a fixed argument set, `--swift --no-open --no-prompt --force`, and threads the caller's staged dir, output dir, app name, and bundle id through. Platform selection maps the `Platforms` type to packager flags:

| `opts.platforms` | Flag |
|------------------|------|
| `macos` | `--macos-only` |
| `ios` | `--ios-only` |
| `all` | *(neither flag, packager emits both)* |

The packager writes a host app target plus a Safari-extension `.appex` target into a generated `.xcodeproj` at `<output>/<appName>/<appName>.xcodeproj`. `runPackager` returns exactly that path when it exists, because the previous run's project sits in the same output dir while the packager runs (set aside as `.<appName>.previous/`, see [Your own native code](#your-own-native-code)) and a search by name would find both; only when that path is missing does it fall back to the project whose basename is `<appName>.xcodeproj`, then to whatever it finds.

The packager writes the app, target and product names in Unicode NFD, so "Café" or a Hangul name comes back decomposed, while viaduct derives the name in NFC. Every lookup by name, the project fallback above, `pickScheme`, and the built `.app` on macOS and iOS, compares the two sides normalized (`5b5e26c`). Compared raw, a successful build of such a name would be reported as "Build failed" with no diagnostic.

With `--force` (always passed) the packager **deletes `<output>/<appName>/` outright** before writing the new project. Everything in it goes, including files a developer added and their target membership; a re-run into the same output dir is only safe because viaduct carries those files over itself ([below](#your-own-native-code)).

**Resource copy vs. symlink.** `--copy-resources` is passed only when `opts.copyResources` is set. The CLI wires that to `--ci` (`copyResources: values.ci || archiveMode`, `src/cli.ts`, so `--archive` and `--export` copy too); the default is `false`, which leaves the project **referencing the staged files in place** (`path = ../../staged_extension/<entry>` for each top-level entry), so a restage reaches the next build without regenerating the project. `--ci` clean-copies them into the project instead, which is what you want for a CI or TestFlight-safe archive. Neither is a live link into Safari: Xcode copies the resources into the `.appex` at build time, so an installed app sees an edit only after a rebuild (checked on a built appex: `Contents/Resources/*.js` are regular files). `--watch` automates that loop ([[CLI Reference]]).

---

## Bundle-identifier patching

`patchProjectBundleIds()` (`packager.ts`) forces every `PRODUCT_BUNDLE_IDENTIFIER` in the generated project file (`project.pbxproj`, or `project.xcproj` on Xcode 27, see [Two project formats](#two-project-formats)) to the intended value: app targets get `bundleId`, extension targets get `bundleId.Extension`. The two rewrites avoid a collision where both targets end up with the same id, the appex regex is written so a user bundle id that itself ends in `.Extension` isn't rewritten into the appex id on a re-run, which would leave both targets identical (`b0c81a1`). The same pass grants `ENABLE_OUTGOING_NETWORK_CONNECTIONS = YES` to every sandboxed target that lacks it, because `xcrun` only grants it to the app target, without it the appex's `URLSession` can't resolve any host and the native proxy dies.

Telling the appex from the app can't rest on an id ending in `.Extension` (`b32a1fb`). The packager names the app target `<id prefix>.<app name>`, so an app called "Extension", the name every emoji- or symbol-only extension name falls back to, ends in `.Extension` too. In `project.xcproj` the appex is the block whose owning target has `"product-type"` app-extension. In `project.pbxproj` it is the exact `<bundleId>.Extension` id when that is present, and the suffix rule only otherwise. `unsandboxAppTarget` and `grantDownloadsFolder` take the bundle id and match the exact appex id as well, so the right target is unsandboxed and the appex alone gets the Downloads grant.

The default id comes from `defaultBundleId(appName)` → `com.viaduct.<slug>`. aqueduct, the name this converter shipped under from 1.18.1 to 1.18.3, kept the same prefix, so re-converting an extension keeps the bundle id an earlier install used. The slug strips non-alphanumerics and drops leading digits (a `CFBundleIdentifier` segment starting with a digit is rejected by parts of Apple's toolchain). It keeps the clean slug **only when the slug is a lossless rendering of the name** — i.e. the name is already `[A-Za-z][A-Za-z0-9]*`. Otherwise (the slug dropped or reordered anything: non-ASCII, a hyphen/underscore, a leading digit, all-symbol) it derives a stable per-name suffix from a SHA-1 of the original name. This is what stops two distinct names that *reduce to the same non-empty slug* — `Foo`/`1Foo`, `Cafe`/`Café`, `MyExt`/`My-Ext` — from collapsing to one id and shadowing each other in LaunchServices; the earlier code only hashed when the slug was *entirely* empty, so those pairs collided (`92fa2ee`). Covered by `test/derive-app-name.test.js` and `test/default-bundle-id.test.js`.

The raw name is the manifest `name` run through `resolveI18nString`, which substitutes every `__MSG_<key>__` token in the string, not only a whole-string placeholder, as Chrome does: `"__MSG_appName__ Beta"` becomes `"Foo Beta"` for the app name, the bundle id and the output directory alike (`fe381aa`). Message names follow Chrome's characters (letters, digits, `_`, `@`). If any token has no message, the raw manifest value is used. The app name itself is sanitized upstream by `deriveAppName(rawName)`, which **whitelists** letters (any script), digits, `-`, and `_` and drops everything else. The name becomes a directory, an `xcodebuild` scheme, and part of the bundle id, and is passed verbatim to `--app-name`, which writes it into the generated `.xcodeproj` XML, so a whitelist (not a blacklist) closes XML / scheme / make-variable injection via characters like `< > & " $ \` ( ) |` (`ba89cc7`).

### Two project formats

Xcode 27 changed what `safari-web-extension-packager` writes. Up to Xcode 26 the project is a `project.pbxproj` plist; from Xcode 27.2 it is `project.xcproj`, a JSON document with trailing commas where each target carries a `"build-settings": { ... }` object of string and string-array values. Every project patch viaduct makes (`setBuildVersion`, `patchProjectBundleIds`, `unsandboxAppTarget`, `grantDownloadsFolder`, `writeAppearanceAwareIcon`) goes through `src/build/xcproj.ts` (`0ae45ba`). `readProjectFile` opens whichever file the project has, `project.pbxproj` first, and the JSON form is edited as text, one `"build-settings"` block at a time, so Xcode's formatting and the trailing commas (which `JSON.parse` rejects) survive. The appex's block is the one whose owning target has the app-extension `"product-type"` (`isExtensionBlock`, found by a string-aware scan in `settingsBlocks`; `b32a1fb`), and a missing setting is inserted after a named neighbour; the outgoing-network and Downloads keys go right after `ENABLE_APP_SANDBOX`. The icon bundle is registered as a `{ "path": "AppIcon.icon", "target-membership": [...] }` line next to the catalog's, with the group chain above it giving the directory on disk. Covered by `test/xcproj-format.test.js`.

Before this (v1.17.0 and earlier, on Xcode 27.2; fixed in v1.18.0), every patch looked for the plist only and silently did nothing. The built app still verified, because the packager had already been given the right bundle id, but the appex had no outgoing-network entitlement, so the native proxy and the WebSocket tunnel failed on every host ("A server with the specified hostname could not be found"); the container app stayed sandboxed, so native messaging could not launch a host; the version stayed `1.0`, so Safari served stale resources across reinstalls; and the Dock icon stayed the packager's white tile. Measured on Claude in Chrome 1.0.104: every `/v1/messages` call answered 401 in the browser (the org only allows the Chrome extension origin) and the proxy retry failed to resolve the host. The entitlements of a built app are the quick check: `codesign -d --entitlements :- "<App>.app/Contents/PlugIns/<App> Extension.appex/Contents/MacOS/<App> Extension"` must list `com.apple.security.network.client`.

> ### ⚠️ The differentiator: verify the *compiled* `.appex`, not the project files
>
> Patching the project file is best-effort. The authoritative check is `verifyBuiltBundleId(appPath, bundleId)` (`packager.ts`), which reads the **built** `Info.plist` of both the app and the compiled `.appex` and confirms their `CFBundleIdentifier`s match intent (`e3e3007`).
>
> This is the check the previous generation lacked: it patched the project but never verified the compiled `.appex`, so Safari could end up registering the **packager-default id** for the wrong extension. `verifyBuiltBundleId` handles both bundle layouts, macOS nests everything under `Contents/`, iOS `.app`s are flat, resolving the `Info.plist` dir per-bundle so iOS builds don't spuriously fail (the old macOS-only `Contents/` paths returned `null` for every iOS app, which the caller treats as a fatal mismatch). If it returns `ok: false`, the build aborts rather than registering the wrong extension with Safari.

Related build-config and iOS hardening: CORS-proxy + build-config hardening (`8255ebc`) and a batch of iOS-build / crash / codegen fixes from a multi-agent bug hunt (`eb71af6`).

---

## Native-messaging handler, CORS proxy, and downloads writer

Apple's packager generates a stub `SafariWebExtensionHandler.swift` that just echoes messages. `writeNativeHandler()` (`packager.ts`) rewrites its `beginRequest(with:)` to do three real jobs inside the sandboxed appex, and is written whenever the extension declares proxy hosts, `nativeMessaging`, or `downloads`, or the conversion passes `--icloud-sync`:

1. **HTTP/CORS proxy**: for `__c2sProxy` messages it performs the request server-side (no browser CORS) and sets the Chrome-extension `Origin` header that Safari forbids JS/DNR from setting.
2. **Native-messaging client**: for `__c2sNM` envelopes it frames the JSON over a loopback TCP connection to a broker running in the (unsandboxed) container app, since the sandbox forbids the appex from exec'ing the host (`05cc244`).
3. **Downloads writer**: for `__c2sDownload` envelopes (`filename`, `base64`, `conflictAction`) it writes the bytes into `~/Downloads` under the requested relative name, creating subfolders, sanitizing path components, and uniquifying (`name-1.ext`) unless asked to overwrite; it replies with the resolved path and size. `grantDownloadsFolder()` sets `ENABLE_FILE_ACCESS_DOWNLOADS_FOLDER = readwrite` on the `.Extension` build configs, which Xcode turns into the `com.apple.security.files.downloads.read-write` entitlement; the sandbox itself stays on, so Safari still registers the appex. This is what makes `chrome.downloads.download()` save a real file with its filename ([[Safari Quirks]] F1a).

4. **iCloud sync** (`--icloud-sync` only): for `__c2sSync` envelopes it runs `getAll` / `get` / `set` / `remove` / `clear` against `NSUbiquitousKeyValueStore.default`, the backing store of `chrome.storage.sync` ([iCloud sync](#icloud-sync---icloud-sync)).

5. **Developer hooks**: every other message goes to `ViaductNativeHooks.handle` ([Your own native code](#your-own-native-code)). A message counts as viaduct's when any key starts with `__c2s` (`isViaductEnvelope`), so the proxy, broker and downloads envelopes, and any envelope a later version adds, never reach the hook. The gate is the first branch in `beginRequest`; a message that isn't a dictionary goes to the hook too. When the hook declines, the reply is the `{"echo": message}` Apple's template sends.

The allowed hosts, Chrome origin, and broker token are baked into Swift `static let` literals. Every value is **whitelisted to characters valid in a hostname/origin/token** before it's spliced in (`allowHosts` → `[a-zA-Z0-9.\-:]`, origin → adds `/`, token → `[a-zA-Z0-9]`), so a malformed manifest can't break out of the Swift string literal (`dab04f1`). The broker side of this, the loopback server that actually launches the native host, is generated by `writeAppBroker()` into the container app, and `unsandboxAppTarget()` drops the app target's sandbox so it can exec the host binary. See [[Runtime Shim]] for how the browser-side shim talks to this proxy. Codegen is covered by `test/native-messaging-handler.test.js`, the hook dispatch by `test/native-hooks-dispatch.test.js`.

### Your own native code

`SafariWebExtensionHandler.swift`, the app's `AppDelegate.swift` and the rest of the project are generated on every run, so native code written into them is gone on the next conversion. It goes in **`ViaductNativeHooks.swift`** instead, or in files of your own.

**The hooks file.** `writeNativeHandler` writes it next to `SafariWebExtensionHandler.swift` (`<App> Extension/`, or `Shared (Extension)/` with `--platforms all`) the first time, and only when it's missing (`ensureNativeHooks`, `src/build/developer-files.ts`). It is added to the handler's own build phases, so it compiles into every extension target. It holds one function:

```swift
enum ViaductNativeHooks {
    static func handle(_ message: Any?, context: NSExtensionContext, reply: @escaping (Any) -> Void) -> Bool {
        return false
    }
}
```

Return `true` and call `reply` exactly once, now or after async work, with anything `JSONSerialization` accepts; return `false` to let viaduct answer with the echo. The file exists whenever the generated handler does, and the other way round: a run that wouldn't otherwise write the handler (no proxy hosts, `nativeMessaging` or `downloads`) still writes it when the previous project had a hooks file. Deleting the file just gets you the no-op again on the next run.

**What reaches it.** Messages the extension sends through Safari's own `browser.runtime.sendNativeMessage`, from its background or an extension page (content scripts can't send native messages in Safari):

```js
browser.runtime["sendNativeMessage"]("application.id", { type: "ping" })
```

The bracket matters. `rewriteNativeMessagingCalls` points every `runtime.sendNativeMessage(` and `runtime.connectNative(` call site (`runtime?.` and `["runtime"].` too) at the shim's bridge, which wraps the message in a `__c2sNM` envelope for the broker and a Chrome native host ([[Safari Quirks]] E15a, `e29b25d`), so a Chrome extension's existing calls keep going to its host and never to the hook. A bracket-accessed method is left alone and reaches the handler as is, and so is a call through a variable holding `runtime`.

**Re-running into the same output dir** (`setAsidePreviousProject`, `finishProject`, `developer-files.ts`):

1. Just before the packager runs, the existing `<output>/<appName>/` is renamed to `<output>/.<appName>.previous/`.
2. The packager writes the new project and viaduct patches it as usual: bundle ids, version, icon, handler, broker.
3. Then the files that are the developer's move back into the new project. Which files viaduct generated comes from `<appName>/.viaduct-files.json`, a SHA-256 of every file it left in the project at the end of the last run (the project file included, the hooks file and the developer's files never). Anything not on that list is the developer's. A file the old project referenced is re-added with the same target membership (the old project is read as `project.xcproj` JSON or, through `plutil -convert json`, as a `project.pbxproj`, and the new one is written in whichever format the current Xcode produced, so a project made on Xcode 26 and re-run on Xcode 27 keeps its membership too). Files no target used come back on disk only. The old hooks file replaces the fresh no-op, even when it moves to `Shared (Extension)/` because `--platforms` changed.
4. A generated file whose hash no longer matches the record was edited. It is regenerated anyway, and the edited copy moves to `<output>/viaduct-backups/<timestamp>/`. A changed project file is saved there too: the membership of the developer's files is carried over, other changes made to it, such as build settings, are not.
5. The record is rewritten and `.<appName>.previous/` removed.

The run prints each kept file with its targets, warns about any whose target or build phase the new project lacks (switching `--platforms` renames the targets), and lists every backup. Nothing is deleted without being listed. `--clean` leaves `<appName>/`, `.<appName>.previous/` and `viaduct-backups/` alone for the same reason (`cleanOutputDir`), matching the names in NFC because the packager creates `<appName>/` decomposed (`21563d4`). It also refuses to empty a directory no run wrote, the home folder, or a parent of the home folder or the current directory ([[CLI Reference]] → `--clean`).

A project from before the record existed has no `.viaduct-files.json`. Then a file counts as generated when the new project has a file at the same path, or when it sits in `<…Extension>/Resources/` (the packager's `--ci` copy of the extension), and only Swift files that differ from the regenerated ones are backed up. That catches a `SafariWebExtensionHandler.swift` edited the way these docs used to recommend.

If a run stops between steps 1 and 5 (the packager fails, an exception, a cancel), its cleanup finishes the carry-over when the new project exists or renames the previous one back when it doesn't. A set-aside project still there at the next run, after a crash, is used as the previous project, and whatever that run left in `<appName>/` moves to `viaduct-backups/`.

Not carried over: the rest of the `.xcodeproj` bundle (shared schemes, `xcuserdata` breakpoints and window state), which refers to target ids the regenerated project doesn't share. Any such file that differs from the new project's is saved to `viaduct-backups/<timestamp>/<appName>.xcodeproj/` and the run says so. A membership in a build phase other than sources, resources, frameworks or headers (a copy-files phase) can't be carried either and gets the "add it back in Xcode" warning.

Tests: `test/native-hooks-created-once.test.js`, `test/rerun-keeps-developer-files.test.js`, `test/rerun-keeps-pbxproj-membership.test.js`, `test/clean-keeps-developer-project.test.js`.

### iCloud sync (`--icloud-sync`)

`--icloud-sync` makes `chrome.storage.sync` replicate through iCloud key-value storage (the shim half is in [[Runtime Shim]] → `storage.sync` over iCloud). The build half lives in `src/build/icloud-sync.ts`:

- **Entitlement.** `writeICloudSyncEntitlements` gives every app and appex target, macOS and iOS, `com.apple.developer.ubiquity-kvstore-identifier = $(TeamIdentifierPrefix)<app bundle id>`. Naming the app's id in both is what makes the app and the extension share one store (each would otherwise default to its own bundle id). The packager's targets get their sandbox and network entitlements from build settings and have no entitlements file, and there is no build setting for iCloud, so the key goes into `viaduct-icloud-sync.entitlements` next to the `.xcodeproj`, named by `CODE_SIGN_ENTITLEMENTS` in every target block (both project formats); Xcode merges the build-setting entitlements into it at signing. A target that already names an entitlements file gets the key added to that file instead.
- **Provisioning.** Nothing extra is passed to `xcodebuild`: the team-signed build already runs automatic signing with `-allowProvisioningUpdates`, which enables iCloud on the App IDs and fetches profiles allowing `<TEAMID>.*` key-value stores. Verified on Xcode 27.2 with a paid team: both `codesign -d --entitlements -` outputs carry `com.apple.developer.ubiquity-kvstore-identifier = V8K8L3ZSD5.com.viaduct.test.syncprobe` next to the sandbox and network entitlements.
- **Native op.** `writeNativeHandler({ icloudSync: true })` writes the handler even when nothing else needs one, dispatches `__c2sSync` to `handleSync`, a Swift extension of the handler class appended to the same file (a separate `.swift` file would need target membership in both project formats). Every call `synchronize()`s first, because a short-lived appex process only sees what the iCloud daemon has written to disk since it last ran, and again after a write so the change is on disk before the process exits. Values are opaque strings the shim encodes, so no JSON-to-plist mapping happens here. A store that won't synchronize (no entitlement) answers with an error, and the shim keeps the data local.
- **Manifest.** The staged manifest gains `nativeMessaging` (`grantNativeMessaging`): without it Safari leaves `runtime.sendNativeMessage` undefined in the background page (measured in Safari Technology Preview), and the background is what talks to the store. Only the staged copy changes, so the native-messaging broker, wired from the source manifest, stays off. The bundle's `.storage.sync` accesses are rewritten to `.storage.__viaductSync` before the shim is staged (`rewriteStorageSyncAccess`).
- **Signing requirements.** iCloud is a restricted entitlement: it needs a provisioning profile, so only a team-signed build can carry it, and Apple gives free personal teams no iCloud capability. `cli.ts` refuses (exit `2`) a run that can't produce such a build (no team, `--temp-load`, `--unsigned`, `--no-shim`) and a team Xcode records as free (`isFreeProvisioningTeam = 1` in `IDEProvisioningTeamByIdentifier` / `IDEProvisioningTeams`; a team Xcode has no record of is let through, and automatic provisioning then reports it). With the flag, a detected team that can't sign fails like a named one instead of being rebuilt ad-hoc, since the ad-hoc app couldn't sync.
- **Verified live** in a hidden Safari Technology Preview with a team-signed test build: a `storage.sync.set` in the background reached `NSUbiquitousKeyValueStore` (read back through `getAll`), and a value written straight into the store arrived in `storage.sync.get` with `onChanged(…, "sync")` carrying old and new values; `ubiquityIdentityToken` was present (signed in to iCloud). Delivery to a second device was not tested.

Tests: `test/icloud-sync-entitlements.test.js`, `test/icloud-sync-rewrite.test.js`, `test/icloud-sync-flag-validation.test.js`.

---

## Signing modes

`buildXcodeProject(xcodeproj, appName, platforms, team?, { teamAutoDetected? })` (`packager.ts`) picks the scheme, builds `Release` into a **throwaway DerivedData dir under `$TMPDIR`** (never the project tree, an iCloud-synced volume stamps the fresh `.appex` with file-provider xattrs that make `codesign` abort), and chooses one of two signing strategies based on whether a `team` is passed:

| | **Ad-hoc** (no `--team`) | **Team-signed** (`--team <id>` / auto) |
|---|---|---|
| `xcodebuild` flags | `CODE_SIGN_IDENTITY=-`, `CODE_SIGN_STYLE=Manual`, empty team/profile, `CODE_SIGNING_REQUIRED=NO` | `-allowProvisioningUpdates`, `CODE_SIGN_STYLE=Automatic`, `DEVELOPMENT_TEAM=<id>`, `CODE_SIGN_IDENTITY=Apple Development` |
| Safari requirement | Needs **"Allow Unsigned Extensions"** toggle | Loads with **no** toggle |
| Persistence across Safari restart | ✗ toggle **resets every Safari session**: must re-enable | ✓ **survives** restarts (`1a6ecef`) |
| Provisioning profile | none | Xcode creates/refreshes one (App Sandbox entitlement requires it) |
| Typical expiry | n/a | Free personal team ≈ **7 days**; paid Developer Program ≈ **1 year** |

Both modes sign **with** the App Sandbox entitlement (the targets set `ENABLE_APP_SANDBOX=YES`), Safari refuses to register a web-extension appex that lacks it, so `CODE_SIGNING_ALLOWED=NO` is deliberately *not* used (it would silently strip the entitlement and the extension would never appear).

**Auto team detection.** With `--team auto` (or plain `--install`) the CLI calls `detectXcodeTeam()` (`packager.ts`), which reads three sources and returns a team id you can actually sign with, so you team-sign without ever knowing or typing the id. The team id is the whole job: the build runs `xcodebuild -allowProvisioningUpdates`, so Xcode mints the development certificate and profile itself.

1. **Xcode's cached team list**, `IDEProvisioningTeamByIdentifier` and `IDEProvisioningTeams`, read from both the `com.apple.dt.Xcode` and `com.apple.dt.xcodebuild` domains. Which key and which domain get written depends on the Xcode version and on what the user has provisioned, so all four are tried.
2. **Provisioning profiles on disk**, `~/Library/Developer/Xcode/UserData/Provisioning Profiles` then `~/Library/MobileDevice/Provisioning Profiles` (Xcode 16 moved the directory, so both are read), newest first. Profiles are CMS-signed but the payload plist sits in the blob as plain XML, so the team id is scanned straight out of the bytes rather than shelling out to `security cms -D` per file. `TeamIdentifier` is the modern key; profiles cut before Xcode 6 carry only `ApplicationIdentifierPrefix`, and the `com.apple.developer.team-identifier` entitlement is read as well.
3. **The keychain**, `security find-identity -v -p codesigning`, then the team id out of the certificate's subject `OU`. Development identities are preferred (`Apple Development`, `Mac Developer`, `Apple Distribution`, `iPhone Developer`), then `Developer ID Application` and `3rd Party Mac Developer Application`: a paid account that has only ever signed notarized releases has nothing else in the keychain, and reading the team off that beats telling the user they have no Apple account. Authoritative when it hits, since the certificate is what `codesign` consumes.

A team id found **on disk is not proof this Mac can sign for it**. Profiles outlive the account that installed them, and installers drop profiles for their vendor's team, so a profile-only match hands `xcodebuild` a team it has no account for and every build dies on `error: No Account for Team "…"` ([#15](https://github.com/Wodiom/Viaduct-CLI/issues/15) auto-detected a third-party vendor's team on a Mac with no Apple account). So only sources 1 and 3 **nominate** a team, the ones that mean an account or a usable certificate exists; the profiles then **choose among those**, newest first, which is how the team you most recently provisioned for wins when the keychain holds several. When nothing usable turns up, detection returns `null` and the build **falls back to ad-hoc**, announced up front, and a warning rather than a failure at the end. Covered by `test/detect-xcode-team.test.js`.

The reason for the breadth: a preference cache alone was not enough. Xcode writes it asynchronously and only after it has provisioned something, so an account that was signed in and could sign perfectly well read as "no Apple account" and dropped to ad-hoc, and the remedy the tool printed ("sign in to Xcode") was one the user had already followed ([#14](https://github.com/Wodiom/Viaduct-CLI/issues/14)). See [[CLI Reference]] for `--team` / `--install`.

**When a detected team still can't sign.** Detection can only be as good as what the machine reports: a certificate expires, an account is revoked, a free team hits Apple's app-id limit. When a team that came from **detection** fails the build for a *signing* reason (`No Account for Team`, `No Accounts` (Xcode 27, no Apple ID signed in), `No signing certificate`, `Signing certificate is invalid` (revoked or expired), `requires a development team`, `No profiles for`, a profile that doesn't match), the build is retried **ad-hoc** rather than throwing the whole conversion away, and returns `adHocFallback: true`. `convert.ts` then treats the run as ad-hoc throughout, so the install skips the team-signed path, the "Allow Unsigned Extensions" warning prints, and the signature check expects ad-hoc instead of failing the run. A team the user **named** with `--team <id>` is never downgraded this way: that is a deliberate request for a signature that survives Safari quitting, so the run fails, says why, and points at signing in to Xcode, `--team auto`, or dropping `--team` for an ad-hoc build ([#19](https://github.com/Wodiom/Viaduct-CLI/issues/19)). Covered by `test/xcodebuild-signing-failure.test.js`.

**Reading a failed build.** `xcodebuild` splits a failure across both streams: the diagnostics that say *why* go to **stdout**, while **stderr** carries only run-destination noise and `** BUILD FAILED **`. Viaduct used to print stderr and fall back to stdout only when stderr was empty, which it never is, so every signing error was reported as a build failure with no cause, in the terminal and in bug reports alike ([#15](https://github.com/Wodiom/Viaduct-CLI/issues/15)). `xcodebuildDiagnostics()` now collects the `error:` lines from both streams, de-duplicated across targets (xcodebuild repeats each one per target), capped at 20, and falls back to the tail of the raw output when a failure carries no diagnostic at all.

The build returns `{ builtApp, derivedDir, adHocFallback? }` with the app still sitting in DerivedData, the installer moves it in one hop (no copy onto the synced project tree) and then deletes `derivedDir`, keeping the signature/seal untouched.

`setBuildVersion()` stamps a unique `MARKETING_VERSION` / `CURRENT_PROJECT_VERSION` on every target first, because the packager hardcodes `1.0 (1)` and Safari keys its cached copy of the resources on the short version, serving **stale JS** across reinstalls until the version is bumped.

### App icon follows the system appearance

**Quirk.** `safari-web-extension-packager` composites the extension's icon onto an opaque **white** plate (gradient + shadow baked into every `AppIcon.appiconset` PNG). macOS 26 then wraps that PNG in its glass squircle, so the Dock/Finder icon of a converted extension stays white in Dark Mode while every other app icon goes dark.

**Handling.** `src/build/appicon.ts`, called from `convert.ts` right after `setBuildVersion`, writes an Icon Composer bundle `AppIcon.icon` next to every `Assets.xcassets` the pbxproj references and registers it (a `PBXFileReference` with `lastKnownFileType = folder.iconcomposer.icon`, a child of the same `PBXGroup`, and a `PBXBuildFile` in the same Resources phase). On Xcode 27's `project.xcproj` the registration is the JSON line described under [Two project formats](#two-project-formats). Xcode 26+ prefers the `.icon` over an `appiconset` of the same name, compiles both appearances into `Assets.car` (`NSAppearanceNameAqua` / `NSAppearanceNameDarkAqua` icon groups, plus the tintable mono variant), and renders the flat `AppIcon.icns` fallback for macOS < 26 from the same bundle. The packager's appiconset is left untouched.

The bundle has one layer, the extension's own glyph, chosen by `sourceIconFor`: the largest `icons` entry, else the largest `action.default_icon`, PNG or SVG only, and only if the file is actually staged and its path stays inside the staged extension (anything else leaves the packager's icon in place). A manifest path with `../` would otherwise copy any PNG or SVG readable on the Mac into the built app (`343a491`). The check is on the path text, so a dev-mode symlink inside the stage still works. The plate is a **single white automatic-gradient `fill` and nothing else**. macOS 27 renders every icon style from that: Default uses the fill as authored, Dark replaces it with the system dark plate, Clear and Tinted go mono, all derived at draw time from the same `Assets.car`. Authoring a `dark` fill specialization (as the first version did, `0.14/0.14/0.15`) is worse, not better: on macOS 27 the system honors it and the plate comes out visibly lighter than every other Dark-style icon on the desktop (`57,56,60` sampled against the system's `39,37,39`); with no specialization the plate is pixel-identical to Apple's own icons. Liquid Glass translucency is on at `0.3`, the value current macOS 27 icons ship with (Icon Composer's default `0.5` visibly washes brand colors toward the plate). Two details that were found empirically with `actool`:

- **Layers render at native pixel size on a 1024pt canvas**, not fit-to-canvas. `imageSize` reads the PNG `IHDR` (or the SVG `viewBox` / `width`+`height`) and `iconComposerJson` sets `position.scale = 0.8 × 1024 / longest side`, so a 128px Chrome icon gets `6.4` and an 800px one `1.024`. Without this a 128px glyph is a dot in the middle of the plate. `0.8` follows the macOS 27 icon style, where the artwork runs out to about 80% of the plate (Apple's Calculator is a 636px layer at scale 1.3); the packager's legacy composite gave the glyph about 75%.
- **Dark grayscale silhouettes vanish on the dark plate.** `glyphStats` converts the PNG to a 32-bit BMP with `sips` and averages the ≥50%-alpha pixels; when coverage is below 85% (it is a glyph, not an opaque square), mean luminance is below 0.3 and mean chroma below 0.12, `invertsInDark` adds a layer `fill-specializations` entry that paints the glyph solid white under the `dark` appearance, the way Apple's own mono logos flip. Opaque squares are never repainted (filling one white would erase whatever is drawn on it) and colored glyphs keep their colors.

Gated on `xcodeMajorVersion() >= 26` (`xcodebuild -version`); older Xcode can't compile `.icon` and keeps the packager's white icon. The `.icon` schema (`fill-specializations`, `position.scale`, `translation-in-points`, `supported-platforms`) was taken from Apple's Landmarks sample's `Landmarks App Icon.icon/icon.json`; Apple publishes no schema. Regression test: `test/appearance-aware-appicon.test.js`.

Verifying a change here is fiddly: IconServices returns the generic document icon for any app under `/tmp`, so copy the built app somewhere under `$HOME` before asking `NSWorkspace.icon(forFile:)` for it, and check the light variant off the `AppIcon.icns` fallback (`iconutil -c iconset`) because a process can't request an appearance the system isn't in. The plate color to match is whatever Apple's own icons render to under the user's `AppleIconAppearanceTheme` (`defaults read -g`), so sample a system icon rendered the same way and compare pixels rather than eyeballing.

---

## Install

`installToSafari(opts)` (`installer.ts`) makes the extension persist:

1. **Move, not copy**, the built app to the target dir (default `~/Applications`, overridable with `--install-dir`) via `moveBundle`, a same-volume rename is atomic and leaves no duplicate behind, and preserves the signature/seal (`bd3bbc7`). It does **not** re-sign: a plain `codesign --sign -` would strip the entitlements and Safari would stop registering the appex.
2. **Register with LaunchServices** via `lsregister -f <dest>`.
3. **Ad-hoc only** (`!opts.signed && opts.safariRestart`): quit Safari and `defaults write com.apple.Safari AllowUnsignedAppExtensions -bool true`; Safari is reopened after step 4. A team-signed build skips this whole dance because it loads without the toggle. `--no-safari-restart` also skips it (gentler mode).
4. **Launch the host app once** (`open <dest>`) so Safari actually registers the appex. With `--background-launch` both launches stay in the background: `open -g -j <dest>` for the app and `open -g -a Safari` for the reopen, so neither takes focus.
5. Confirm with `pluginkit`, `bundleRegistered()` matches the **appex** id (`<bundleId>.Extension`), not a bare substring, so it doesn't report success when only the app (not the extension) appears.

### The host app runs while Safari does

When the extension uses native messaging, the container app hosts the broker (`writeAppBroker`, `packager.ts`), so it has to be running whenever the extension talks to a native host. It runs exactly as long as Safari does (`86b9f20`):

- **Started on demand by the extension.** When a native call finds nothing listening on the broker's port, the appex (`launchBroker` in the generated `SafariWebExtensionHandler`) opens the app's broker URL, `<app bundle id>.broker:launch`, with `NSWorkspace.open(_:withApplicationAt:configuration:)` and `activates = false`, waits up to 10 s for the broker, and retries the call. It retries only when the first connect failed, because a round-trip that broke after connecting may already have been acted on. Concurrent calls wait on one lock instead of each launching. The app's `Info.plist` registers the scheme as `$(PRODUCT_BUNDLE_IDENTIFIER).broker` (`registerBrokerUrlScheme`). The appex derives the app's id from its own id minus `.Extension`, because the sandbox won't let it read the app's `Info.plist` (`Bundle(url:)` on the containing app returns nil, checked live). A sandboxed launch opens a URL rather than passing an argument because, per Apple's `NSWorkspace.OpenConfiguration.arguments` docs, a sandboxed caller's launch arguments are ignored.
- **A failed launch isn't retried by every queued call.** If the open reports an error (the app was moved or trashed while Safari still has its extension loaded) or the broker never comes up, the appex sets `launchRetryAfter` 30 s out, and calls fail fast until then instead of each waiting out the same 10 s behind the lock (`91d45c3`). A call that reaches a broker clears it. Checked live by moving the running app out of `~/Applications` and killing it: every extension request in the following 20 s completed at once.
- **Windowless when the extension starts it.** The window is ordered out in `applicationWillFinishLaunching`, before it is drawn. A launch URL arrives in `application(_:open:)` before `applicationDidFinishLaunching`, which sets `launchedByExtension`. Any other launch shows the window again. `NSApplication.launchIsDefaultUserInfoKey` can't be used for this: it came back `false` for a plain `open` of the app, because AppKit restores the window on launch (checked live).
- **Quits with Safari.** An `NSWorkspace.didTerminateApplicationNotification` observer terminates the app once no `com.apple.Safari` or `com.apple.SafariTechnologyPreview` is running and its window isn't on screen. The ids are matched exactly: Safari's helper apps (`com.apple.Safari.SandboxBroker`, `com.apple.SafariPlatformSupport.Helper`) share the prefix and keep running. With the window open, the app quits when the window closes instead (`applicationShouldTerminateAfterLastWindowClosed` returns `true` once no Safari is running).
- **A user quit sticks for that Safari session.** Claude in Chrome polls its native port about every 150 ms, so an app the extension restarts on demand would be back before Finder could trash it. `applicationWillTerminate` records the running Safari sessions (`pid@launchDate`) under `ViaductDeclinedBrowserSessions` in the app's defaults, and clears the key when no Safari is running. An extension launch during a recorded session terminates straight away, before the broker starts. When the appex sees the app exit without a broker, it sets `launchDeclined` and stops launching until a call reaches a broker again, so a quit costs one brief relaunch. The record is ignored in a new Safari session, and a user launch clears it. A crash or `kill -9` never reaches `applicationWillTerminate`, so the next native call brings the broker back.

macOS's automatic termination still has to be held off while the app runs windowless: it reaps an idle windowless app and wipes the broker's host map, so `applicationDidFinishLaunching` holds a background activity for the whole process lifetime.

**The setup button no longer quits.** Apple's template button, *Quit and Open Safari Settings…*, opens Safari's settings and then terminates the app. That quit would count as the user's and turn native messaging off for the rest of the Safari session, and the button is the first thing a user clicks after installing. So `writeAppBroker` also patches the app target: `ViewController.swift`'s `terminate(nil)` becomes `self.view.window?.close()`, and `Script.js` / `Main.html` drop "Quit and" from the label. Builds without native messaging keep Apple's button unchanged.

**History.** Until `86b9f20` a per-user LaunchAgent (`~/Library/LaunchAgents/<bundleId>.broker.plist`, `open -g -W <app> --args --viaduct-broker`, `RunAtLoad` + `KeepAlive`) kept the app running from login onward, with or without Safari. It relaunched the app after every quit, so the app could never stay quit and Finder refused to delete it: *"The item “Claude.app” can’t be moved to the Trash because it’s open."* `cc15125` hid the window on the agent's relaunches, and `e759a30` had the app boot the agent out on quit. Both were superseded by running the app on demand. `open -W` exits 0 however the app ended (checked against `kill -9` and a quit Apple event), so launchd couldn't tell a quit from a crash anyway.

**Reinstalling replaces a running app.** `installToSafari` first removes any broker LaunchAgent an earlier install left (`removeLegacyBrokerAgent`, keyed on the id of the bundle already at the destination and on the new id), then stops a process running from the destination with `SIGTERM` (`stopRunningApp`). It uses a signal rather than a quit Apple event, because a quit while Safari runs would be recorded as the user's. The extension starts the new app on its next native call.

**Uninstall.** `uninstallFromSafari(appName, installDir?)` removes a leftover broker LaunchAgent, stops the running app, unregisters (`lsregister -u`) **before** deleting so LaunchServices drops the appex record cleanly, then removes the `.app`. A leftover agent is keyed on the app's bundle id, which may be a custom `--bundle-id` rather than `com.viaduct.<name>`, so uninstall reads the installed bundle's **real `CFBundleIdentifier`** off disk (before the `rmSync`, layout-aware for both macOS-nested and iOS-flat `Info.plist`) and falls back to the derived default only when that read fails (`92fa2ee`). It guards hard against path traversal and non-`.app` targets: the resolved path must be a direct child of the install dir and an actual `.app` directory, so `--uninstall "../../../Other"` can never `rmSync` an arbitrary bundle. `parsePluginkitList()` / `listSafariExtensions()` back `--list`, parsing `pluginkit -mv` output and requiring an absolute path per line so malformed rows are skipped rather than surfaced as garbage.

---

## Verify

`verifyInSafari(bundleId)` (`verify.ts`) backs `--verify` (`33e9bce`). It nudges Safari to scan extensions (`open -a Safari`), then **polls `pluginkit` for up to ~10s**: registration lands asynchronously after Safari launches, so an immediate single query races it and flips the exit code spuriously. It reports two independent facts:

- **Registered**: `bundleRegistered()` over the verbose `pluginkit -mAvvv` block.
- **Enabled**: `parseEnabled()` over the **compact** `pluginkit -mv` listing. The enabled/disabled state is not in the verbose block; it lives in the **flag (election) column** at the start of each compact line. Per `man pluginkit`, `+`/`!` mean the user elected to use it → `true`, `-` means elected to ignore → `false`, and a blank/`=`/`?` column means no election recorded → `null` (not "disabled"). Older regexes that scanned the verbose block for `"enabled"=N` were dead on real output, and a bare `\bdisabled\b` scan false-flagged any extension whose path merely contained the word "disabled".

A `null` enabled state means "registered, couldn't confirm enabled", best-effort, not failure. Covered by `test/verify.test.js`. See [[Testing and Debugging]] for the full reinstall cycle.

---

## iPhone and iPad

`--platforms ios --install` puts the converted app on a physical device, and `--ipa` writes it to a file instead. Both build through `buildIosApp()` (`packager.ts`); the device side is `src/build/ios-device.ts`. With `--platforms ios` and neither flag the build stays the generic one described above, and `--platforms all` builds and installs the macOS app.

### Picking the device

Before converting anything, the CLI runs `xcrun devicectl list devices --json-output <tmp>`, and `parseDeviceList()` keeps the physical iOS and iPadOS devices: `reality` must be `physical` (simulators say `simulated`) and `platform` must be `iOS` (an iPad reports `iOS` as well) or `iPadOS`. It reads devicectl's `properties` dictionary and falls back to the `hardwareProperties`, `deviceProperties` and `connectionProperties` fields that devicectl 651 marks deprecated, since those are all an older Xcode writes. A device counts as reachable when it is paired and its connection state is anything but `unavailable`. `disconnected` means no tunnel is up yet but devicectl can open one, which is how a phone on Wi-Fi looks. For every reachable device, `devicectl device info lockState` reports `passcodeRequired`, `true` while the device is locked.

`selectDevice()` then picks one. `--device` matches a name in any case, a UDID, or a CoreDevice identifier, exactly. Without it the pick is the one device that is paired, reachable and unlocked. None, several, or a named device that is locked or out of reach stops the run with exit `1` on a single `✗` line listing every paired device with its state, for example `"iPhone 15 Pro" (00008130-…, connected over Wi-Fi, locked)`. The Viaduct app shows a run's `✗` line as the reason it failed, so the whole explanation has to fit on that one line. A locked device is refused up front because devicectl can't mount the developer disk image on it, and the install would fail after the build with "The operation failed because the device was still locked."

### Signing

An iPhone or iPad installs only an app signed by a team whose provisioning profile lists the device, so the iOS build never falls back to ad-hoc. The team is detected as for macOS (`detectXcodeTeam`). When nothing is found the CLI exits `1` before converting, and a team that then fails to sign fails the build with the xcodebuild error and the Xcode → Settings → Accounts fix, with no ad-hoc retry. The signing flags are the macOS team-signing ones: `-allowProvisioningUpdates`, `CODE_SIGN_STYLE=Automatic`, `DEVELOPMENT_TEAM=<id>`, `CODE_SIGN_IDENTITY=Apple Development`.

For an install the build first targets the device itself, `-destination id=<udid>` with `-allowProvisioningDeviceRegistration`, so Xcode registers the device with the team; a free team's profile lists only devices registered that way. xcodebuild only lists a device it already holds a connection to, though, and a phone devicectl reaches over Wi-Fi was missing from `xcodebuild -showdestinations` on Xcode 27.2, failing the build with "Unable to find a destination matching the provided destination specifier". On that error the build is retried for `generic/platform=iOS`, and then the team's profile has to list the device already. A paid team's usually does; with a free team, open Xcode → Window → Devices and Simulators with the device connected once. The app comes out of `Build/Products/Release-iphoneos`.

There is no option for choosing a keychain identity by name or SHA-1. Automatic signing picks the identity, and naming one would mean manual signing with a hand-picked profile, which `-allowProvisioningUpdates` no longer maintains.

A free personal team's profile expires after about 7 days, after which the app stops launching. After a device install the run reads the built app's profile and prints the re-run reminder only when it isn't a paid team's (or can't be read); every signed `.ipa` gets the reminder.

### Installing and verifying

After `verifyBuiltBundleId`, which already handles the flat iOS bundle layout, the app is moved next to the project (`<output>/<App>.app`) and installed with `xcrun devicectl device install app --device <udid> <app>`, which replaces an earlier install of the same bundle id. A failed install prints devicectl's error on one `✗` line, keeps the app, prints the `devicectl` command to retry with, and exits `1`. `devicectlError()` builds that line from the JSON: each `NSLocalizedDescription` down the `NSUnderlyingError` chain, then the innermost `NSLocalizedRecoverySuggestion`. The run prints `Installed on "<name>" (<udid>)`, never `Installed →` or `Installed:`, because the Viaduct app reads those two as a local app path to open.

`--verify` runs `devicectl device info apps --device <udid> --bundle-id <id>` and fails the run unless the app is listed. What is left happens on the device: Settings → Apps → Safari → Extensions, turn the extension on, and set its website access to Allow when it has content scripts, since Safari on iOS also defaults to Ask.

### Developer Mode

`parseDeviceList()` also reads Developer Mode, from `state.developerModeStatus` (a one-key dictionary, `{"enabled": {…}}`) or the deprecated `deviceProperties.developerModeStatus` string. An `--install` onto a device that reports it off stops before the build with exit `1`: devicectl installs a team-signed app without Developer Mode, but the app never opens. A device that doesn't report it is tried as before.

### Install result file

`--result <file>` is written once, by `report()` in `main()`, on every path an iOS install can end: the device listing failed, no usable device, Developer Mode off, no team to sign with (`errorKind: "signing"`), a missing input or a failed download, the conversion threw, the build failed, the install failed, `--verify` didn't find the app, a signal (including one during the device lookup, `955efdf`), or success. It is there for Viaduct for macOS, which keeps installs on a phone current and needs to know what happened without reading the log.

On success, `readProvision()` (`src/build/provision.ts`) decodes the built app's `embedded.mobileprovision` with `security cms -D` and reads `CreationDate`, `ExpirationDate` and `TeamIdentifier.0` with `plutil -extract` (the certificate data in the profile won't convert to JSON). A profile valid for 30 days or more is a paid team's, anything shorter a free team's, the same line the app draws. `version` is the manifest's `version`, not the bundle version, which is a build stamp.

On failure, `classifyIosError()` (`src/build/ios-result.ts`) turns what stopped the run into an `errorKind`. Before the build it goes by the device's state; after, by the text xcodebuild or devicectl printed:

| errorKind | When | What the app does |
|---|---|---|
| `unreachable` | device not paired or not reachable, no device at all, or devicectl lost the connection or timed out | retries quietly |
| `locked` | device locked, including devicectl's "developer disk image could not be mounted" | retries quietly |
| `developerModeOff` | Developer Mode off, or devicectl says so | tells the user |
| `appLimit` | a free team's 3 apps per device, or its 10 new App IDs a week | tells the user |
| `signing` | `SIGNING_FAILURE` in the build output, or a dangling `.mobileprovision` input path | tells the user |
| `build` | any other xcodebuild failure | tells the user |
| `other` | anything else, including a device listing that failed and a choice between several devices | tells the user |

When the device pick fails, the result names the device it was about, with that device's real state as the kind: the one `--device` named, or, when none was named, the only reachable device (a locked phone gives `locked`) or the only paired one (`dd64de2`). Several matching devices is the user's choice to make, not a device to wait for, so it is `other` with no device.

`buildIosApp()` returns `{ failure }` with `xcodebuildDiagnostics()` on a failed build, and the conversion carries it, or devicectl's install error, on `ConvertResult.iosFailure`. The result's `error` is the first line of that text.

### .ipa export

`--ipa <file.ipa>` builds for `generic/platform=iOS` (or for `--device`, to register it) and `packageIpa()` moves the app into a `Payload/` directory inside DerivedData and zips it with `ditto -c -k --norsrc --noextattr --noacl --keepParent`. Those flags keep Finder info, quarantine and ACLs out of the archive, so it unpacks into a bundle `codesign --verify --deep --strict` accepts. A signed `.ipa` carries the development profile and installs on the devices that profile lists, from Finder or Apple Configurator. `--unsigned` builds with `CODE_SIGNING_ALLOWED=NO`, so the app has no signature and no embedded profile; it is for tools that sign it themselves, and no device installs it as it is. `--ipa` is a separate flag rather than an `-o` ending in `.ipa` because `-o` is the directory holding the project, the staged extension and the report.

### Cancelling a build or an install

`xcodebuild`, on both platforms, and every `devicectl` call run through `runKillable()` (`src/util.ts`) instead of `spawnSync`. A synchronous spawn blocks Node's event loop, so the `SIGTERM` the Viaduct app sends on Cancel waited until the build or install had finished by itself. Each child now starts `detached`, as the leader of its own process group, and a `SIGINT`, `SIGTERM` or `SIGHUP` to node is passed to the whole group by `stopChildren()` (`SIGKILL` after 5 s if it is ignored). All three are a cancel, and the run's cleanup handlers listen for the same list (`FORWARDED_SIGNALS`, `6df8c8f`), so a closed terminal or a dropped ssh session removes scratch and writes `--result` like Ctrl-C does. Once the children have exited, the conversion cleans up and exits `130`. The DerivedData dir of an interrupted build and devicectl's JSON scratch dir are registered with `removeOnExit()`, because the code that normally deletes them is still awaiting the killed command when the process exits. Covered by `test/cancel-stops-xcodebuild.test.js` and `test/cancel-stops-devicectl.test.js`; device parsing and selection by `test/ios-device-list.test.js` and `test/ios-device-select.test.js`, and the flag rules by `test/ios-flag-validation.test.js`, all with stubbed tools, so no device or Xcode is needed.

---

## Distribution: archive, export, upload

A converted extension that you ship to other people goes out as an archive, the same `.xcarchive` Xcode's **Product → Archive** makes, re-signed for one distribution method. `--archive`, `--export <method>` and `--upload` do that from the command line (`6dd9d54`), so porting your own extension to the App Store or TestFlight no longer needs a trip through Xcode's Organizer.

```bash
viaduct ./my-extension --archive                              # <out>/<App>-macOS.xcarchive
viaduct ./my-extension --export developer-id                  # + <out>/<App>-macOS-developer-id/<App>.app
viaduct ./my-extension --platforms all --export app-store     # macOS .pkg and iOS .ipa for App Store Connect
viaduct ./my-extension --export testflight --upload --build-number 42
```

### Archiving

`archiveAndExport()` (`src/build/archive.ts`) runs in place of the dev build, after every project patch. For each platform `--platforms` names (`macos`, `ios`, or both for `all`) it runs

```
xcodebuild -project … -scheme … -configuration Release -destination generic/platform=<macOS|iOS>
  -archivePath … -allowProvisioningUpdates CODE_SIGN_STYLE=Automatic DEVELOPMENT_TEAM=<team>
  CODE_SIGN_IDENTITY="Apple Development" archive
```

in a temp dir and then moves the result to `<output>/<AppName>-macOS.xcarchive` or `<output>/<AppName>-iOS.xcarchive`. The temp dir is for the same reason the dev build uses one: archiving and exporting both sign, and a file-provider volume such as `~/Desktop` stamps fresh bundles with xattrs `codesign` rejects. `verifyBuiltBundleId` then checks the archived app, as it does a dev build.

- **A team is required.** Nothing distributes an ad-hoc app, so there is no ad-hoc fallback: the team comes from `--team`, or is detected as for `--install` when `--team` is omitted, and with none found the run exits `1` before converting.
- **Resources are copied**, as with `--ci`, so the project an archive came from holds its own files rather than references into `staged_extension/`, which the next conversion into the same output dir replaces.
- **Version.** A dev build stamps a throwaway `1.0.<n>` so Safari reloads its files (see [Signing modes](#signing-modes)). An archive carries the extension's own version instead, since App Store Connect shows it and orders releases by it: `MARKETING_VERSION` is the manifest `version` after `transformManifest` cut it to Apple's limits (three parts, each ≤ 65535, so `0.0.3.3` becomes `0.0.3`), and `CURRENT_PROJECT_VERSION` is `--build-number`, or the current Unix time when it is omitted. App Store Connect refuses a build number it has already seen for a version, and two Chrome releases that differ only in their fourth part become the same Apple version, so the build number is what tells them apart; the Unix time only grows. `--build-number` is not a config-file key for the same reason: a fixed one fails the second upload.
- **Cancel** works as for any build: `xcodebuild` runs through `runXcodebuild` / `runKillable`, so `SIGTERM` stops its process group, the temp dir goes with it, and the run exits `130` (`test/cancel-stops-archive.test.js`).

### What App Store Connect checks that the packager's project lacks

- **App category (Mac).** App Store Connect rejects a Mac app whose `Info.plist` has no `LSApplicationCategoryType`, and the packager's project sets none. `setAppCategory()` adds `INFOPLIST_KEY_LSApplicationCategoryType` to the Mac app target, the one build-settings block with `INFOPLIST_KEY_NSPrincipalClass = NSApplication` (never the appex or the iOS app), in both project formats. It defaults to `public.app-category.productivity`; `--app-category utilities` or the full UTI picks another. This is only the Finder/App Store hint; the listing's category is still chosen in App Store Connect.
- **App Sandbox (Mac).** The Mac App Store takes sandboxed apps only. A conversion that uses native messaging unsandboxes the container app so its broker can launch the native host ([above](#native-messaging-handler-cors-proxy-and-downloads-writer)), so `storeProblems()` reads the archived app's entitlements (`codesign -d --entitlements - --xml`) and warns before any export but `developer-id` and `development`, pointing at `--export developer-id`. A category that is still missing (a project with no recognizable Mac app target) is warned about the same way. Checked live: a Claude in Chrome archive gets the warning, ColorPick's doesn't.
- **App icon (iOS).** App Store Connect refuses a large icon with transparency. The packager's `universal-icon-1024@1x.png` is RGBA, but every pixel of its white plate is opaque, and `actool` compiles it as `Opaque: true` in `Assets.car` (compared with an alpha-stripped copy: identical renditions). On Xcode 26+ the app's `AppIcon.icon` replaces it anyway, and an iOS archive's `Assets.car` lists every 1024px `AppIcon` rendition as opaque. Nothing to patch.
- **Not set by viaduct:** `ITSAppUsesNonExemptEncryption` (export compliance is your legal answer; App Store Connect asks for every build without it), and everything that lives in App Store Connect rather than the build: the app record, screenshots, description, privacy answers. An upload needs the app record to exist with the same bundle id first.

### Exporting

`--export <method>` (it implies `--archive`) writes an `ExportOptions.plist` with `exportOptionsPlist()` and runs `xcodebuild -exportArchive -archivePath … -exportPath … -exportOptionsPlist … -allowProvisioningUpdates`. Signing is automatic: the archive is development-signed and the export re-signs it for the method, letting Xcode create the distribution profiles it needs.

| `--export` | `method` (Xcode ≥ 15.3 / older) | Extra keys | Product in `<out>/<App>-<platform>-<method>/` |
|---|---|---|---|
| `app-store` | `app-store-connect` / `app-store` | `manageAppVersionAndBuildNumber = false` | macOS `<App>.pkg`, iOS `<App>.ipa` |
| `testflight` | `app-store-connect` / `app-store` | the same, plus `testFlightInternalTestingOnly = true` | macOS `<App>.pkg`, iOS `<App>.ipa` |
| `developer-id` | `developer-id` | | `<App>.app` (macOS only) |
| `development` | `debugging` / `development` | | macOS `<App>.app`, iOS `<App>.ipa` |

Every plist also carries `teamID`, `signingStyle = automatic` and `destination = export`, or `upload` with `--upload`. Xcode 15.3 renamed the methods and warns on the old names, so `exportMethodName()` picks by `xcodebuild -version`. `manageAppVersionAndBuildNumber` is off because Xcode would otherwise rewrite the build number during an upload, and the archive would no longer match what was uploaded. `testflight` is an App Store Connect build that only internal testers can install; it can never go to external testing or App Review, which is the reason to choose it over `app-store`. The export folder also keeps xcodebuild's `ExportOptions.plist`, `DistributionSummary.plist` and `Packaging.log`.

`--upload` (`app-store` and `testflight` only) uploads to App Store Connect with the Apple account signed in to Xcode; nothing is written locally. The build appears in App Store Connect → TestFlight once Apple has processed it.

**Developer ID is not notarized.** The exported app is signed with the Developer ID Application certificate and the hardened runtime, and Gatekeeper rejects it (`spctl`: "Unnotarized Developer ID") until you notarize and staple it: zip the app, `xcrun notarytool submit <zip> --keychain-profile <profile> --wait`, `xcrun stapler staple <App>.app`. viaduct does not notarize.

**Certificates.** `development` signs with Apple Development, `developer-id` with Developer ID Application, `app-store` and `testflight` with Apple Distribution (plus Mac Installer Distribution for the macOS `.pkg`). Only the team's Account Holder or an Admin can create the distribution and Developer ID certificates; with that role `-allowProvisioningUpdates` lets Xcode create cloud-managed ones on its own. Without one the export fails with xcodebuild's own error, for example `error: exportArchive No signing certificate "Mac Installer Distribution" found` (an `app-store` export on a team with no distribution certificate), followed by one `✗` line naming the certificate and where to create it: Xcode → Settings → Accounts → Manage Certificates → +. A missing account and a missing App Store Connect app record get their own hint.

### Output and failures

Progress lines are `✓ Archive → <path>`, `✓ Exported (<method>) → <path>` and `✓ Uploaded the <macOS|iOS> build to App Store Connect`; the closing block on stdout has one line per artifact:

```
  Archive: <out>/<App>-macOS.xcarchive
  Export:  <out>/<App>-macOS-development/<App>.app
  Uploaded: App Store Connect (macOS)
```

`Export:` names the `.app`, `.pkg` or `.ipa`, or the folder when it holds none of them. The run does not use `--result`: that file describes an install on an iPhone or iPad for the Viaduct app, and an archive is not one.

A failed archive exits `1`, with the signing fix when xcodebuild failed for a [signing reason](#signing-modes). A failed export or upload keeps the archive (it still prints `Archive:`, and Xcode's Organizer can distribute it), prints the `✗` line, and exits `1`.

Verified live on Xcode 27.2 with team `V8K8L3ZSD5` and ColorPick: the macOS archive passes `codesign --verify --deep --strict`, carries `0.0.3 (<build>)` and the category, and its Info.plist names the team; `--export development` produced an Apple Development-signed app; `--export developer-id` produced a Developer ID-signed app with the hardened runtime; `--platforms ios --archive` produced a signed iOS archive. App Store and TestFlight exports and uploads were not run, since they would have created a distribution certificate on the team; the missing-certificate error above came from running that export without `-allowProvisioningUpdates`, which cannot create anything.

---

## Temp-load

`writeTempLoadInstructions(stagedDir)` (`tempload.ts`) backs `--temp-load`: it **stages only**: no Xcode project, no build, no signing, and drops a `SAFARI_LOAD_INSTRUCTIONS.md` next to (not inside) the staged dir, so the doc doesn't pollute the folder Safari loads or a `--zip` archive. This targets Safari's **"Add Temporary Extension…"** button in Safari → Settings → Developer, which loads an unpacked extension folder directly (`d7e94ab`).

It's the **fastest iteration loop**: no compile at all, with one catch: temporary extensions must be **re-added after every Safari restart** (and still need "Allow Unsigned Extensions", which also resets each restart). Use it while iterating on the shim; switch to `--install --team` once you want persistence.

---

### See also
- [[Conversion Pipeline]], produces the staged payload this subsystem packages
- [[CLI Reference]], `--install`, `--team`, `--verify`, `--device`, `--ipa`, `--unsigned`, `--archive`, `--export`, `--upload`, `--build-number`, `--app-category`, `--temp-load`, `--uninstall`, `--install-dir`, `--no-safari-restart`, `--ci`
- [[Runtime Shim]], the browser side of the native HTTP/CORS proxy
- [[Testing and Debugging]], the reinstall cycle and stale-cache pitfalls
- [[Limitations and FAQ]], signing expiry and unsigned-toggle resets
