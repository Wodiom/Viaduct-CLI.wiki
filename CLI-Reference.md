# CLI Reference

`viaduct` is the command-line interface that converts a Chrome extension into a Safari Web Extension. This page documents every flag, its default, the standalone modes, exit codes, and copy-paste recipes.

It is installed with `npm install -g @wodiom/viaduct` and converts for Safari only. Firefox conversion moved to [lavaduct](https://github.com/Wodiom/Lavaduct) in 3.0; see [`--browser`](#browser).

All flags on this page are parsed in [`src/cli.ts`](https://github.com/Wodiom/Viaduct-CLI/blob/main/src/cli.ts) via Node's `node:util` `parseArgs`. Where the `## Options` block in the [README](https://github.com/Wodiom/Viaduct-CLI/blob/main/README.md) and `cli.ts` disagree, this page follows `cli.ts`.

## Synopsis

```bash
viaduct <input> [options]
viaduct <in1> <in2> …              # batch: several inputs in one run
viaduct <input> --analyze          # report only, no conversion
viaduct --doctor                   # check local toolchain
viaduct --list                     # list registered Safari Web Extensions
viaduct --uninstall <AppName>      # remove a previously installed app
viaduct --logs <name>              # dump a --debug build's persisted debug log
viaduct <input> --export <method>  # release archive + export for distribution
viaduct <input> --test [--test-url <url>]…  # build, then run it in a hidden Safari Technology Preview
```

### What `<input>` accepts

`<input>` is a positional argument. It may be any of:

| Input | Notes |
|-------|-------|
| `.zip` archive | Extracted with macOS-native `ditto` (falls back to `unzip`). |
| `.crx` (Chrome) | The CRX container is parsed (v2 and v3 headers) and the embedded ZIP is unpacked. The Chrome extension id is recovered from the CRX public key and injected as `manifest.key` (`34d4724`). |
| `.xpi` (zip-based) | Treated as a ZIP. |
| Unpacked extension directory | The folder holding `manifest.json` is passed through directly (no extraction; `xattr -cr` is *not* run on your source tree). |
| Chrome Web Store URL | e.g. `https://chromewebstore.google.com/detail/<name>/<id>` (legacy `chrome.google.com/webstore/detail/…` also works). The 32-char extension id is pulled from the URL and the `.crx` is fetched from Google's `clients2` CRX endpoint. |
| Edge Add-ons URL | e.g. `https://microsoftedge.microsoft.com/addons/detail/<name>/<id>`. The `.crx` is fetched over https from Microsoft's extension update service. |
| Opera add-ons URL | e.g. `https://addons.opera.com/en/extensions/details/<name>/`. The `.crx` is fetched from `addons.opera.com/extensions/download/<name>/`. |
| Direct `.crx` / `.zip` download URL | `http(s)` link to the package itself; downloaded and detected by magic bytes. |

**Magic-byte detection.** Archive type is sniffed from the file's leading bytes (`Cr24` → CRX, `PK\x03\x04` → ZIP), *not* from the file extension, so a CRX renamed to `.zip`, or a zip-based `.xpi`, still converts. The suffix is only a fallback when the bytes are inconclusive. (Verified in `src/input/extract.ts` `sniffArchiveKind` / `extractExtension`, and `src/input/download.ts` `inferKind` for downloads.)

For URLs, if the endpoint returns HTML (an error page or captcha) or an empty body, viaduct fails with an actionable message instead of writing a broken archive. Very large or policy-gated Web Store extensions that the on-demand CRX endpoint declines will report that explicitly, download the `.crx` manually and pass the local path.

**Batch.** Passing more than one input converts each independently; one bad input does not abort the rest, and the run exits non-zero if any input failed (`33e9bce`). See [Batch mode and exit codes](#batch-mode) below.

Security: extraction rejects archives containing symlinks and any entry that escapes the extraction directory (zip-slip guard) in `assertNoPathEscape`. A zip or CRX whose entries add up to more than 2 GB uncompressed is refused before anything is unpacked, with `✗ Refusing archive: it expands to X GB, over the 2.0 GB limit for an extension (likely a decompression bomb).` and exit `1` (`fc5cf65`).

## Options

Grouped logically. Every flag below is parsed in `cli.ts`. Booleans default to `false` unless noted.

### Input / Output

| Flag | Alias | Argument | Default | Description |
|------|-------|----------|---------|-------------|
| `--output` | `-o` | `<dir>` | `./<AppName>_Safari` | Output directory. Default is `<AppName>_Safari` under the current working directory (`src/convert.ts` `outputDir`). A blank value (`-o ""`, or `"output": ""` in a config file) exits `2` with `--output needs a directory (got an empty value).` rather than resolving to the current directory (`6507b98`). Converting into the same directory again regenerates the Xcode project but keeps your own files in it, `ViaductNativeHooks.swift` included, in the targets they were in, and saves edits to generated files under `viaduct-backups/` (*Your own native code* on [[Build and Install]]). |
| `--bundle-id` | | `<id>` | `com.viaduct.<app>` | Reverse-DNS bundle id for the host app. Default derived by `defaultBundleId` (`com.viaduct.<slug>`, leading digits stripped; an 8-hex SHA-1 suffix whenever the slug isn't a lossless copy of the name, i.e. the name has anything beyond `[A-Za-z][A-Za-z0-9]*`, so distinct names stay distinct). aqueduct, the name this converter shipped under from 1.18.1 to 1.18.3, kept the same prefix, so re-converting an extension still produces the id an earlier install used. Validated: letters/digits/hyphens, dot-separated, each segment starts with a letter, 2+ segments, invalid ids exit `2`. |
| `--app-name` | | `<name>` | extension's name | Host app name. Sanitized (`deriveAppName`) to letters/digits/`-`/`_`. |
| `--min-safari` | | `<ver>` | `15.4` | Safari `strict_min_version`. Use `18.4` for `world:MAIN` content scripts. Validated as 1 to 3 dot-separated integers (e.g. `15.4`); invalid exits `2`. Default is `DEFAULT_MIN_SAFARI_VERSION` in `src/manifest/manifest.ts`. |
| `--platforms` | | `all` \| `macos` \| `ios` | `macos` | Target platform(s). Anything else exits `2`. `ios` together with `--install` or `--ipa` builds the iOS app for a physical device (see [Signing & Install](#signing--install)); `all` still builds and installs the macOS app only. |
| `--browser` | | `safari` | none | Accepted so viaduct 2 command lines keep working, and ignored: viaduct converts for Safari only. Any other value exits `2` before anything else runs (see [below](#browser)).

<a id="browser"></a>
> **`--browser`.** viaduct 2.x routed `--browser firefox` to a separate Firefox converter. Since 3.0, `--browser safari` (or `--browser=safari`) is accepted and changes nothing. `--browser firefox` prints, on stderr, `✗ viaduct converts for Safari only. Firefox conversion moved to lavaduct: npm install -g @wodiom/lavaduct` and exits `2`; any other value prints `✗ Invalid --browser "<value>". viaduct converts for Safari only.` and exits `2`. The check runs right after argument parsing, ahead of the config file and the standalone modes, so `--browser firefox --version` exits `2` too. `browser` is not a config-file key; one in `viaduct.config.json` is ignored with a warning like any unknown key.

### Build modes

| Flag | Argument | Default | Description |
|------|----------|---------|-------------|
| `--ci` | | off | Clean-copy resources into the generated project instead of referencing the staged files in place. Use for CI / TestFlight. Default (off) the project points at `<output>/staged_extension/`, so a restage reaches the next Xcode build without regenerating the project (`src/convert.ts`: `copyResources: values.ci || archiveMode`). Either way the built appex carries its own copies: an edit reaches an installed app only through a rebuild. `--archive` and `--export` always copy. |
| `--temp-load` | | off | Stage the extension only, no Xcode project, no build. Produces a folder + instructions for **Add Temporary Extension…** in Safari → Settings → Developer (`src/build/tempload.ts`, `d7e94ab`). Cannot be combined with `--install` (exits `2`). |
| `--watch` | | off | Convert, then keep watching the extension directory and re-run on every change until Ctrl-C (see [below](#watch)). Needs a single unpacked directory as input; an archive, a URL, a batch, `--analyze` or `--result` exits `2`. Not persistable. |
| `--zip` | | off | Also emit a distributable `.zip` of the staged extension (`<AppName>_SafariExtension.zip` in the output dir). |
| `--clean` | | off | Wipe the output directory before staging, dropping stale leftovers (`a40114e`). It leaves `<AppName>/`, the Xcode project, which the packager replaces anyway and whose files of yours the run carries over, and `viaduct-backups/`; the project is recognized even though the packager writes its name decomposed (NFD, `21563d4`). Delete those yourself to start from nothing. It refuses, with `✗ Refusing to --clean <dir>: …` and exit `1`, when the directory holds something but nothing a run writes (`staged_extension/`, `CONVERSION_REPORT.md`, `SAFARI_LOAD_INSTRUCTIONS.md`, `viaduct-backups/`, `.<AppName>.previous/`, or an `<AppName>/` holding `.viaduct-files.json` or its `.xcodeproj`), and when it is the home folder or a parent of the home folder or of the current directory (`f68d338`). The current directory itself is fine when a run wrote it, so `cd MyExt_Safari && viaduct ../ext -o . --clean` works (`bdb3805`). |
| `--no-build` | | off (builds) | Generate the `.xcodeproj` but do **not** run `xcodebuild`. Cannot be combined with `--install` (exits `2`). |
| `--open-xcode` | | off | Open the generated `.xcodeproj` in Xcode when done (`a40114e`). |

<a id="watch"></a>
> **`--watch`** (`src/watch.ts`). After the first conversion, viaduct watches the extension's root (the folder holding `manifest.json`) recursively, waits until changes have been quiet for 300 ms, and compares the tree with the last conversion that succeeded. The first comparison point is the tree as it was just before the first conversion started, and the watch checks against it once as soon as it starts, so a file saved while that conversion was running (a build takes minutes) is picked up (`a9759f9`). Dotfiles and dot-directories (`.git`, editor swap files), `node_modules` and an output directory inside the tree are ignored. An edit to an existing file is a **content** change; a file added, removed or renamed, or any edit to `manifest.json`, is **structural**. Then it re-runs the cheapest stage that gets the change into Safari:
>
> | Run | Content change | Structural change | Then, in Safari |
> |-----|----------------|-------------------|-----------------|
> | `--temp-load` | restage | restage | Settings → Extensions → **Reload** on the temporary extension |
> | `--no-build` | restage | restage + regenerate the Xcode project | build and run in Xcode |
> | `--no-build --ci` | regenerate the project | regenerate the project | build and run in Xcode |
> | a build | full conversion: rebuild | full conversion: rebuild | with `--install`, nothing: replacing the app reloads the extension |
>
> Staging is part of every row because the staged folder is a transformed copy of the source, never a link to it. A build rebuilds for any change because Xcode copies the staged files into the appex. A `--no-build` restage that adds a top-level entry to the staged folder regenerates the project too, since the project lists those entries one by one.
>
> Re-runs print what a normal run prints, framed by `↻ changed cs.js: restaging …` and `✓ Restaged in 0.4s. <what to do next>`. They never wipe the output (`--clean`), open Xcode (`--open-xcode`), quit Safari, or bring the host app forward (a reinstall launches it hidden, as with `--background-launch`). A failed re-run prints its error and `✗ Re-conversion failed; fix the error and save again. Still watching.`; the next change is compared against the last conversion that succeeded, so a structural change whose run failed is still handled when the fix is a plain edit. A failed first conversion starts the watch too, and the next change runs a full conversion. Ctrl-C, SIGTERM or SIGHUP prints `Stopped watching.` and exits `130`, stopping a build in progress first (`6df8c8f`).
>
> A `--debug` build does not reload itself through the RPC bridge. The bridge's `runtime.reload()` restarts the context Safari already holds with the resources it already read (WebKit's `WebExtensionContext::reload` unloads and loads the same `WebExtension` object, whose resource cache survives), and reaching the bridge from the CLI would mean `do JavaScript` into a Safari tab, which posts the token to whatever site that tab shows. Safari's own Reload button is what re-reads a temporary extension's folder.

### Signing & Install

| Flag | Argument | Default | Description |
|------|----------|---------|-------------|
| `--install` | | off | Install the built app to the install dir and register it with Safari. Requires a build (rejects `--no-build` / `--temp-load`, exits `2`). Plain `--install` with no `--team` triggers Xcode team auto-detection (see `--team`). With `--platforms ios` it builds the iOS app for a physical device, team-signs it, and installs it on a paired iPhone or iPad with `xcrun devicectl device install app` (`src/build/ios-device.ts`); the device comes from `--device` or is picked automatically, before anything is built. `--install-dir`, `--no-safari-restart` and `--background-launch` only apply to the macOS install. With `--platforms all` it installs the macOS app, as before. See [[Build and Install]]. |
| `--uninstall` | `<name>` |, | Standalone mode, remove the installed `<name>.app` and unregister it. Honors `--install-dir`. See [Standalone modes](#standalone-modes). |
| `--install-dir` | `<dir>` | `~/Applications` | Install / uninstall target directory (`src/build/installer.ts`; `~` is expanded). |
| `--team` | `<id>` | ad-hoc / auto with `--install` | Sign with a 10-char Apple Developer Team ID → real signing, so the extension **persists across Safari quits** (no unsigned toggle). `--team auto` (or plain `--install`) auto-detects the team via `detectXcodeTeam`: Xcode's cached team list (both keys, both preference domains) or the codesigning identity in the keychain, with the provisioning profiles on disk choosing between them (newest first). A team id that appears *only* in a profile is ignored, because a profile can name a team this Mac has no account for and every build then dies on `error: No Account for Team` (issue #15). When a team does reach `xcodebuild` the result is **checked against the artifact** — `codesign -dvv` on the built `.appex` (`verifySigning`, `src/build/verify.ts`) — and a bundle that came out ad-hoc anyway **exits non-zero**, not behind `--verify`, on the same footing as an install that didn't land. When no team is found at all, the run warns up front and the announced ad-hoc fallback is a **warning, not a failure** (issue #14); an **auto-detected** team that then fails the build for a signing reason is retried ad-hoc the same way, while a team you named with `--team <id>` fails the run instead of being silently downgraded. Omit `--team` entirely for ad-hoc signing, which is left unchecked. Free personal teams expire in ~7 days, re-run to re-sign. Validated: exactly 10 uppercase alphanumerics or the literal `auto` (else exit `2`). (`a40114e`) An iOS device build (`--platforms ios` with `--install`, or `--ipa` without `--unsigned`) needs a team, because an iPhone or iPad won't install an ad-hoc app: when detection finds none the run exits `1` before converting anything, telling you to sign in to Xcode → Settings → Accounts, and a team that fails to sign fails the build with no ad-hoc retry. There is no flag for picking a keychain identity by name or SHA-1: the build uses Xcode's automatic signing with `-allowProvisioningUpdates`, and naming one identity would mean manual signing with a hand-picked profile. |
| `--verify` | | off | After `--install`, check that Safari registered the extension and that it is enabled (`src/build/verify.ts`). Requires `--install` (exits `2` otherwise). A registered-but-disabled or unregistered result makes the run exit non-zero; "enabled unknown" is best-effort and not a failure (`33e9bce`). Signing is **not** part of this flag — it is checked on every run that asks for a team (see `--team`). With `--platforms ios` it asks the device instead (`devicectl device info apps --bundle-id`), fails the run if the app isn't there, and then prints the step left to do on the device: Settings → Apps → Safari → Extensions → enable the extension. |
| `--no-safari-restart` | | off (restarts) | With `--install`, do **not** quit/relaunch Safari and do not set the "Allow Unsigned Extensions" toggle. |
| `--background-launch` | | off (opens visibly) | With `--install`, launch the host app with `open -g -j` (hidden, no activation). The launch still makes PlugInKit register the appex, but no window opens over whatever is on screen. Built for the Viaduct app, which finishes its converting animation and then opens the host app itself. |
| `--device` | `<name\|UDID>` | the only usable device | With `--platforms ios`: the iPhone or iPad to install on. Matches the device's name in any case, its UDID, or its CoreDevice identifier, exactly (no partial names). Without it, the run picks the one paired device that is reachable (USB or Wi-Fi) and unlocked; none, or more than one, stops the run with exit `1` on a single `✗` line listing every paired device and what is wrong with it (not reachable, locked). A named device that is locked or out of reach fails the same way. With `--ipa`, builds for that device so Xcode can register it with the team. Needs `--install` or `--ipa` (exit `2` otherwise). `--doctor` lists the names and UDIDs. Not persistable in a config file. |
| `--ipa` | `<file.ipa>` | none | With `--platforms ios`: write a development-signed `.ipa` (a zip of `Payload/<App>.app`) instead of installing. Its own flag rather than `-o ….ipa`, because `-o` names the directory that holds the Xcode project, the staged extension and the report, and config files persist it. Must end in `.ipa`; rejects `--install`, `--no-build`, `--temp-load` and batch runs (exit `2`). Not persistable. |
| `--unsigned` | | off | With `--ipa`: build with code signing off (`CODE_SIGNING_ALLOWED=NO`), for an `.ipa` you sign with your own tooling. No device installs it as it is, so it is never the default and needs this flag. Rejects `--team` and `--device` (exit `2`); a `team` from a config file is dropped with a warning instead. Not persistable. |
| `--result` | `<file>` | none | With `--platforms ios --install`: write the outcome of the install to `<file>` as one JSON object, however the run ends. Success: `{ok: true, bundleId, version, teamId, account, profileExpires, device}`, where `version` is the manifest version, `account` is `free` (7-day profile) or `paid`, and `profileExpires` is ISO 8601 (`teamId`, `account` and `profileExpires` are `null` when the profile can't be read). Failure: `{ok: false, errorKind, error, device}`, with `errorKind` one of `locked`, `unreachable`, `developerModeOff`, `appLimit`, `signing`, `build`, `other`. It is written for the early stops too: a cancel during the device lookup, a missing input, a failed download, and no team to sign with (`signing`) (`955efdf`). See [[Build and Install]]. Without `--platforms ios --install` exit `2`; in a batch exit `2`. Not persistable. |

### Distribution

Build a release archive and export it for the App Store, TestFlight or Developer ID, in place of the dev build (`6dd9d54`). How it works, what App Store Connect checks and which certificates each method needs: [[Build and Install]] → Distribution.

| Flag | Argument | Default | Description |
|------|----------|---------|-------------|
| `--archive` | | off | Build a team-signed release `.xcarchive` per `--platforms` target: `<output>/<AppName>-macOS.xcarchive` and/or `<AppName>-iOS.xcarchive`. Needs a team: `--team`, or detected when `--team` is omitted; none found exits `1`, with no ad-hoc fallback. Carries the manifest version as `CFBundleShortVersionString`, copies resources as `--ci` does, and adds the Mac app's `LSApplicationCategoryType`. Rejects `--install`, `--temp-load`, `--no-build`, `--unsigned`, `--ipa`, `--device` and `--watch` (exit `2`). Prints `  Archive: <path>` per platform. |
| `--export` | `app-store` \| `testflight` \| `developer-id` \| `development` | none | Archive (implies `--archive`), then `xcodebuild -exportArchive` with a generated `ExportOptions.plist` (automatic signing, the team, `destination export`) into `<output>/<AppName>-<platform>-<method>/`: `.pkg` (macOS App Store/TestFlight), `.ipa` (iOS) or `.app`. `testflight` is an App Store Connect build for internal testers only. `developer-id` is macOS only (`--platforms ios`/`all` exit `2`) and is not notarized. A `--debug` build exported for anything but `development` exits `2`. Prints `  Export:  <path>`. A failed export keeps the archive and exits `1`. |
| `--upload` | | off | With `--export app-store` or `testflight`: `destination upload`, sending the build to App Store Connect with the Apple account signed in to Xcode instead of writing it locally. Any other method, or no `--export`, exits `2`. Prints `  Uploaded: App Store Connect (<macOS\|iOS>)`. |
| `--build-number` | `<n>` | Unix time | With `--archive`/`--export`: `CFBundleVersion`, 1 to 3 dot-separated numbers (else exit `2`). App Store Connect refuses a build number it has already seen for a version. Not persistable: a fixed one fails the second upload. |
| `--app-category` | `<c>` | `productivity` | With `--archive`/`--export`: the Mac app's `LSApplicationCategoryType`, as a short name (`utilities`, `developer-tools`) or the full UTI (`public.app-category.utilities`). Only Apple's App Store categories are accepted, the games subcategories (`action-games`, …) included; anything else exits `2` (`979601b`). A config-file `app-category` is ignored on runs that don't archive. |

> **`--team` takes a value.** In `cli.ts`, `team` is `{ type: "string" }`, so `--team` must be followed by `auto` or a team id; the README writes it `--team <id|auto>`. "Plain `--install` auto-detects" is achieved by *omitting* `--team`, not by a bare `--team`. `detectXcodeTeam` never takes a team from a provisioning profile alone: only Xcode's accounts and the keychain's signing certificates nominate a team, and the profiles only pick between those.

### Conversion toggles

| Flag | Argument | Default | Description |
|------|----------|---------|-------------|
| `--no-shim` | | off (shim on) | Do **not** generate/inject the compatibility shim (`src/convert.ts`: `generateShim: !values["no-shim"]`). See [[Runtime Shim]]. |
| `--no-oauth-bridge` | | off (bridge on) | Do **not** wire the Safari OAuth / `externally_connectable` bridge (`src/runtime/oauth-bridge.ts`). |
| `--keep-module` | | off (strips it) | Keep `background.type: "module"` instead of stripping it. The converted background page then loads the service worker as `<script type="module">` (`69b1cb4`). Also affects `--analyze` (the preview honors this, so the previewed manifest matches an actual convert). |
| `--panel-query` | `<q>` | derived from the bundle | Override for the query the side-panel page gets when Safari opens it as a popover. Without the flag, `derivePanelWindowQuery` (`src/runtime/shim.ts`) reads the bundle for the extension's own standalone-window form of that page, `windows.create({url: "<panel>?mode=window&sessionId=${id}"})`, and keeps the literal head's complete `key=value` pairs (`mode=window`); the literal nearest the call is the one that counts, a permission popup whose head ends in a dynamic value contributes nothing, and a bundle whose window forms disagree yields nothing, majority or not, since a wrong query can break a panel and no query is the status quo. The page is matched the way the shim's panel-doc block matches it: the declared `side_panel` path, else a `sidepanel` file name. The result is baked into the shim (`ShimConfig.panelQuery`) and written into the panel document's URL at boot with `history.replaceState`, synchronously, ahead of the `?tabId=` write; only a bare URL gets it (a page the extension opened with any query of its own, its window mode with a session id or a permission-only popup, stays untouched), and a plain action popup is never touched. The rationale: Chrome docks a side panel and opens it bare; Safari shows it as a popover, which is a standalone window, so the form the extension built for a window is the one that matches. Live: Claude in Chrome 1.0.94 with no flags opens its classic panel this way instead of an embed of claude.ai Safari cannot frame ([[Safari Quirks]] E11, [[Tested Extensions]]). `--panel-query ""` opens the page bare. See [[Runtime Shim]]. |
| `--page-script` | `<file>` | none | Copies `<file>` into the bundle as `viaduct-page-script.js` and loads it in every HTML page the extension ships (popup, side panel, options, offscreen), right after the shim and before the page's own scripts. Not the generated background page, not content scripts. A missing file stops the conversion. It is for a fix only one extension needs, which does not belong in the shim. Without the flag, viaduct looks for `~/.viaduct/page-scripts/<chrome-id>.js` (the id Chrome derives from the manifest `key`, so it is stable across versions of one bundle; `VIADUCT_PAGE_SCRIPTS` moves the directory) and loads that, so the fix applies on every conversion of that extension; the flag still wins when both exist. Example: [[Tested Extensions]] has the Claude in Chrome script, filed as `fcoeoabgfenejglbffodgkkbkcdhcgfn.js`. |
| `--debug` | | off | Emit the shim with debug tracing enabled: `shimSource({ debug: true })` flips the compiled-in `__C2S_DEBUG__` gate to `true` and splices the persistent ring-buffer logger (`src/runtime/debug-ring.js`) into the staged shim. Every gated trace then also lands in `storage.local` under `__viaduct_debug_log__` (last 2000 entries, writes batched ~1 s), tagged with a timestamp and a `background`/`content`/`page` context label. The ring also tees `console.error`/`console.warn`. A `--debug` build additionally carries the token-gated RPC bridge (`src/runtime/debug-rpc.js`) that lets a page drive the extension headlessly; its token is written next to the report as `debug-rpc.token`. Read the log with `--logs` or the console one-liner in [[Testing and Debugging]]. A default conversion carries **no** ring-buffer write path and no bridge at all. Rejects `--no-shim` (exits `2`). Dev builds only. |
| `--icloud-sync` | | off | Make `chrome.storage.sync` sync across the user's Macs, iPhones and iPads through iCloud key-value storage (`NSUbiquitousKeyValueStore`) instead of staying on the device (`src/build/icloud-sync.ts`, `src/runtime/icloud-sync.js`). The app and the appex both sign with `com.apple.developer.ubiquity-kvstore-identifier = $(TeamIdentifierPrefix)<bundle id>` (one store shared by both; on iOS too), the native handler gains the `__c2sSync` op, the staged manifest gains `nativeMessaging` (without it Safari hides `runtime.sendNativeMessage` from the background), and the bundle's `.storage.sync` is rewritten to `.storage.__viaductSync`. Needs a team-signed build from a **paid** Apple Developer Program team: refuses (exit `2`) no team (`--team` absent without `--install`, or nothing detected), `--temp-load`, `--unsigned`, `--no-shim`, and a team Xcode lists as a free personal team (`isFreeProvisioningTeam = 1`), since Apple gives free teams no iCloud. A detected team that can't sign fails instead of falling back to ad-hoc. Allowed with `--no-build` without a team. A change on another device arrives when the extension's background next reconciles (2 s after it starts, 1.5 s after a local write, then every minute), not instantly: the appex is short-lived, so iCloud can't push into it. Persistable. How it works: [[Runtime Shim]] → storage.sync over iCloud, [[Build and Install]] → iCloud sync. |
| `--force` | | off | Convert despite blocking errors. Without it, a blocking issue count `> 0` aborts with a non-zero exit (`src/convert.ts`). |
| `--strict` | | off | Treat warnings as blocking too (CI gate). Changes `countBlocking` to also count `warning`-severity issues (`src/analyze/report.ts` `countBlocking`). With `--analyze`, exits `1` if any warning or error that isn't auto-fixed remains (`877982c`). |

### Analysis

| Flag | Argument | Default | Description |
|------|----------|---------|-------------|
| `--analyze` | | off | Analyze and report only, no conversion. Prints issues **and** previews the exact manifest rewrites the converter would apply (side-effect-free `transformManifest`). |
| `--json` | | off | With `--analyze`, print a machine-readable JSON report. **Only valid with `--analyze`, `--devices` or `--test`** (else exit `2`). In JSON mode, even a corrupt archive / missing manifest, or a manifest field of the wrong type that the analysis trips over, emits parseable `{"error": …, "convertible": false}` rather than a stack trace (`8cd6fd3`). A missing input or a failed download prints that object too, under `--analyze --json` and `--test --json`, and so does a `--test` pre-check that fails (`955efdf`). The `--analyze` report always carries `hostAppFeatures`, the features that need the Xcode-built host app (`nativeMessaging` for native messaging, `downloads` for `chrome.downloads` files, `proxy` for backend requests sent with Chrome's origin or a forbidden header), `[]` when none apply (see [[Analyzer]]). With `--test`, print the test result as one JSON object (see [Testing](#testing)); stdout then holds only that object, and the lines a conversion normally prints there move to stderr. A conversion that fails before the test prints `{"ok": false, "error": …}`. |
| `--report` | `<file>` |, | With `--analyze`, also write the report to `<file>`, JSON if `--json`, else Markdown. **Only valid with `--analyze`** (else exit `2`). |
| `--baseline` | `<file>` |, | With `--analyze`, compare against an earlier `--analyze --json` report and gate the exit code only on issues it doesn't list. Issues match on category + message + file, never the line, so an issue that only moved is still known. An issue reported once per extension (`extensionWide`: the favicon, hardcoded extension URL and chrome://settings checks) matches its baseline entry in any file, so one that moved to another file doesn't count as new and doesn't fail `--strict` (`499b4a6`). Output tags each issue `[new]` or `[baseline]`, lists the ones fixed since, and the JSON gains `new` per issue plus a `baseline` object (see [[Analyzer]]). **Only valid with `--analyze`** and a single input (else exit `2`); a missing or malformed baseline also exits `2`. Used by the [[GitHub Action]]. |

<a id="testing"></a>
### Testing

| Flag | Argument | Default | Description |
|------|----------|---------|-------------|
| `--test` | | off | After the build, run the extension in a hidden Safari Technology Preview and report what ran (`src/build/smoke.ts`): whether the background started, which `content_scripts` entries injected on each `--test-url`, the uncaught errors and unhandled rejections from extension contexts (these fail the run), and the `console.error` calls (reported, not failing). Exits `1` on any failure. The build is a `--debug` build (it rides on the ring buffer and the RPC bridge) with test markers added, signed with a team (auto-detected as with `--install`; no usable team exits `1` before building), and gets bundle id `com.viaduct.test.<app>` unless `--bundle-id` is given, so it never shares storage, enable state or an install path with a real conversion. It is registered with PlugInKit from the output directory, enabled in STP's `Extensions.plist`, and unregistered afterwards; the STP it launched is quit and its settings entry removed. Safari itself is never touched. Needs STP installed and **not running** (exit `1` otherwise, before building). Full walkthrough in [[Testing and Debugging]]. |
| `--test-url` | `<url>` | `https://example.com/` | With `--test`, a page to open. Repeatable; pages are opened one after another in background tabs. Must be `http://` or `https://` (else exit `2`). |

### Diagnostics

| Flag | Alias | Default | Description |
|------|-------|---------|-------------|
| `--doctor` | |, | Standalone mode, verify local toolchain (`xcrun`, `safari-web-extension-packager`, `xcodebuild`, `plutil`, `pluginkit`, `ditto`, `osascript`, `lsregister`), then check for `devicectl` and list the paired iPhones and iPads (name, model, OS, UDID, and whether each is reachable and unlocked). See [Standalone modes](#standalone-modes). |
| `--devices` | |, | Standalone mode, list the paired iPhones and iPads. With `--json`, a JSON array of `{udid, name, model, connection, locked, developerMode}`: `connection` is `usb`, `wifi` or `unavailable`; `locked` is only known for a connected device and `developerMode` when devicectl reports it, `null` otherwise. See [Standalone modes](#standalone-modes). |
| `--logs` | `<name>` |, | Standalone mode, dump the persisted `__viaduct_debug_log__` ring buffer of an installed `--debug` build. `<name>` matches the app name or bundle id (case/punctuation-insensitive) against Safari's on-disk extension storage at `~/Library/Containers/com.apple.Safari/Data/Library/WebKit/WebExtensions/Default/<bundle-id>.Extension (<team>)/LocalStorage.db` and the same layout in Safari Technology Preview's container (`com.apple.SafariTechnologyPreview`), preferring whichever store was written most recently; the WAL trio is snapshotted to a scratch dir and queried read-only, so Safari can stay open. See [Standalone modes](#standalone-modes). |
| `--quiet` | `-q` | off | Suppress progress messages. Warnings and errors still print. Ignored when `-v` is also present (`setQuiet(quiet && !verbose)`). |
| `--verbose` | `-v` | off | Verbose output. |

### Meta

| Flag | Alias | Default | Description |
|------|-------|---------|-------------|
| `--config` | | `./viaduct.config.json` if present | Load defaults from a JSON file keyed by long-flag name. CLI flags override config; explicit path that doesn't exist, a file that isn't valid JSON, or one that isn't a JSON object, exits `2`. See [Config file](#config-file). (`33e9bce`) |
| `--list` | |, | Standalone mode, list Safari Web Extensions registered with this user (via `pluginkit`). (`33e9bce`) |
| `--help` | `-h` |, | Print help and exit `0`. |
| `--version` | |, | Print the bare version number (e.g. `3.0.0`) and exit `0`. It is the `package.json` version, the same one a conversion prints on its first progress line (`viaduct 3.0.0`). |

## Standalone modes

These modes run before the conversion path and do not take an input archive the usual way. They are checked in `main()` in this order: `--version`, `--help`, `--doctor`, `--devices`, `--list`, `--uninstall`, `--logs`. The first one present wins. `--version` and `--help` run before the config file is read, so they exit `0` whatever config is present (`df6144c`).

| Mode | What it does | Exit behavior |
|------|--------------|---------------|
| `--version` | Prints the package version (or `unknown` if unreadable). | Always `0`. |
| `--help` / `-h` | Prints the full usage/help text. | Always `0`. |
| `--doctor` | Runs the toolchain checks listed under [Diagnostics](#diagnostics); prints `ok`/`fail` per tool with an install hint. Then reports `devicectl` and the paired iPhones and iPads; a missing `devicectl` (Xcode before 15) or an unreadable device list is a warning, since only an iOS device install needs them. | `0` if **all** toolchain checks pass, `1` if any fail. The iOS lines never change the exit code. |
| `--devices` | Lists the paired iPhones and iPads with their connection, lock state and Developer Mode; `--json` prints them as an array. Takes no input and no option besides `--json`, `-q` and `-v` (exit `2`). A devicectl failure prints `{"error": "…"}` with `--json`. | `0`, or `1` when devices can't be listed. No devices is `[]` and `0`. |
| `--list` | Lists registered Safari Web Extensions (bundle id + path); prints a friendly note if none. | Always `0`. |
| `--uninstall <name>` | Removes `<name>.app` from the install dir and unregisters it from Safari (`uninstallFromSafari`). Honors `--install-dir`. An empty name exits `1`. | `0` on success, `1` on failure. |
| `--logs <name>` | Prints one line per persisted debug-log entry (`ISO time [context] message`) for the installed extension matching `<name>` (`src/runtime/debug-logs.ts`). An empty name, no match, an ambiguous match, or an extension without a recorded log exits `1` with the reason (the last one names `--debug` as the fix). | `0` on success, `1` on failure. |

<a id="config-file"></a>
### Config file (`--config`)

viaduct reads defaults from `./viaduct.config.json` automatically if present, or from an explicit `--config <file>` (`33e9bce`). The file is JSON keyed by long-flag name and reads exactly like the CLI:

```json
{
  "bundle-id": "com.example.myext",
  "min-safari": "18.4",
  "team": "auto",
  "ci": true
}
```

- **Precedence:** a flag the user typed on the CLI always wins; config fills the rest. (Provenance is detected by scanning `argv`, including the `-o` short alias for `--output`.) That holds for conflicts too: a config boolean (`install`, `no-build`, `archive`, `debug`, `icloud-sync`, `test`, …) that can't run with a flag typed on the command line is dropped with `Config "<key>" ignored: it can't run with --<flag>.` instead of failing the run. A config `verify` on a run that installs nothing is dropped with a warning too. A config `export` is a method, not a boolean, so it doesn't give way. Two typed flags that conflict, or two config keys, still exit `2` (`75f5225`).
- **Shape:** the file must be a JSON object. An array, a string or `null` exits `2` with `Could not use <path>: it must be a JSON object of options …` (`df6144c`). `--version` and `--help` answer before the config is read, so a broken config never stops them.
- **Allowed keys** (`CONFIG_KEYS`): `output`, `bundle-id`, `app-name`, `min-safari`, `platforms`, `ci`, `zip`, `no-build`, `open-xcode`, `install`, `install-dir`, `no-safari-restart`, `background-launch`, `team`, `no-shim`, `no-oauth-bridge`, `keep-module`, `panel-query`, `page-script`, `force`, `strict`, `verify`, `clean`, `debug`, `icloud-sync`, `test`, `archive`, `export`, `upload`, `app-category`. One-shot/meta flags (`analyze`, `doctor`, `list`, `version`, `json`, `report`, `baseline`, `config`, `help`, `quiet`, `verbose`, `uninstall`, `logs`, `temp-load`, `watch`, `device`, `ipa`, `unsigned`, `build-number`, `test-url`) are **not** persistable (`test-url` is a list, and config values are strings or booleans).
- **Type-checked:** boolean keys must be a real `true`/`false`, a string like `"false"` is rejected (it would be truthy in JS and silently flip the flag on). Unknown keys warn and are skipped.
- Config-supplied values are overlaid *before* validation, so a config `bundle-id`/`team`/`min-safari` is validated exactly like a CLI one.
- **Batch:** per-extension keys (`output`, `app-name`, `bundle-id`) from config are dropped with a note for batch runs.

<a id="batch-mode"></a>
### Batch mode

Passing multiple positionals converts each independently (`33e9bce`). Single-file / single-extension flags are rejected for batch and exit `2`:

- `--output` (one directory can't hold several extensions, omit it; each gets its default `./<App>_Safari`)
- `--report` (names a single file)
- `--baseline` (describes one extension)
- `--json` (emits one object per extension → not parseable as one stream; run one at a time)
- `--app-name` / `--bundle-id` (apply to one extension)
- `--ipa` (names a single file)

One failing input does not abort the batch; the run exits `1` if any input failed, `0` if all succeeded. That includes `--analyze`: an input whose analysis throws is reported and the batch goes on (`8cd6fd3`). Ctrl-C mid-download is routed through cleanup so scratch dirs don't leak.

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success. Conversion completed / analysis found nothing blocking / standalone mode succeeded. |
| `1` | Runtime failure or blocking result: conversion didn't complete, an input that doesn't exist or couldn't be downloaded, an archive over the 2 GB expansion limit, a `--clean` that refused its directory, a blocking issue count `> 0` without `--force`, `--analyze` found blocking issues (with `--baseline`, new ones), an install/verify the user requested didn't land, a team that reached `xcodebuild` but produced an ad-hoc (or wrong-team, or unsigned) bundle, `--doctor` failed a check, `--uninstall` or `--logs` failed (including an empty name), an iOS device build or `--archive` with no team that can sign, an archive that failed or an `--export`/`--upload` that failed (the archive is kept), no usable iPhone or iPad (or several) for `--install`, a device with Developer Mode off for `--install`, a device install or on-device `--verify` that failed, a `--test` that found a problem or could not run (Safari Technology Preview missing or already running, no team that can sign, a build that came out ad-hoc), or (in batch) any input failed. |
| `2` | Usage error: unknown/invalid flag, invalid `--platforms`/`--bundle-id`/`--min-safari`/`--team`, a `--browser` other than `safari`, illegal flag combination (`--install` with `--no-build`/`--temp-load`, `--verify` without `--install`, `--debug` with `--no-shim`, `--json` without `--analyze` or `--devices`, `--report` or `--baseline` without `--analyze`, `--result` without `--platforms ios --install` or in a batch, `--devices` with an input or another option, `--ipa`/`--device`/`--unsigned` without `--platforms ios`, `--ipa` with `--install` or a path not ending in `.ipa`, `--device` without `--install`/`--ipa`, `--unsigned` without `--ipa` or with `--team`/`--device`, `--test` with `--analyze`/`--no-build`/`--temp-load`/`--install`/`--no-shim`/`--platforms ios`/`--archive`/`--export`/`--watch`, `--test-url` without `--test` or not `http(s)://`, `--watch` with an archive or URL input, a batch, `--analyze` or `--result`, `--archive`/`--export` with `--install`/`--temp-load`/`--no-build`/`--unsigned`/`--ipa`/`--device`/`--watch`, an unknown `--export` method, `--upload` without `--export app-store`/`testflight`, `--export developer-id` for iOS, `--debug` with an `app-store`/`testflight`/`developer-id` export, an invalid `--build-number`/`--app-category` or either without an archive, `--icloud-sync` with `--temp-load`/`--unsigned`/`--no-shim`, without a team-signed build or with a free personal team), missing `<input>`, a bad `--config` (missing, not JSON, or not a JSON object) or batch flag, a blank `--output`, an `--app-category` outside Apple's list. An unknown flag or a missing `<input>` also prints the help text. |
| `130` | Interrupted (SIGINT, SIGTERM or SIGHUP); routed through cleanup (`6df8c8f`). A running `xcodebuild` or `devicectl` gets the same signal first (its whole process group), and the run exits once it has stopped. The only way a `--watch` run ends, unless the watcher itself fails (`1`). |

### How `--strict` / `--force` affect exit

The blocking count comes from `countBlocking(issues, strict)`, issues with `severity === "error"`, plus `warning`-severity issues when `--strict`, **excluding** anything already `autoFixed`.

- **Convert path** (`src/convert.ts`): if blocking `> 0` and **not** `--force`, it prints `"<n> blocking … Re-run with --force to convert anyway."` and the run exits `1`. `--force` proceeds regardless. `--strict` widens what counts as blocking.
- **Analyze path** (`--analyze`): returns `1` when the blocking count is `> 0`, else `0`. Because auto-fixed issues are excluded, `--analyze` and a real convert agree on the verdict. With `--strict`, `--analyze` exits `1` if **any** warning or error that isn't auto-fixed remains. The analyze exit code was fixed in `146b6ca` (and `process.exitCode` is set rather than calling `process.exit()` so a piped `--json` payload isn't truncated).
- **Analyze with `--baseline`**: the same `countBlocking(…, strict)`, but over the issues the baseline doesn't list. A known error doesn't fail the run; a new one does. With `--strict` a new warning fails it too, a known one doesn't. `--force` doesn't change the analyze exit code, with or without a baseline. The JSON `blocking` and `convertible` still describe the whole extension (what a convert would do); the gate count is `baseline.blocking`.

## Common recipes

Convert directly from a Chrome Web Store URL (the `.crx` is fetched automatically):

```bash
viaduct "https://chromewebstore.google.com/detail/ublock-origin-lite/ddkjiahejlhfcafbddmgiahcphecmpfh"
```

Analyze only, report issues and preview the manifest rewrites, no conversion:

```bash
viaduct ./my-extension.zip --analyze
```

Machine-readable analysis for CI (pipe to `jq`):

```bash
viaduct ./my-extension.zip --analyze --json | jq '.convertible'
```

Build and check the conversion in a hidden Safari Technology Preview, on two pages, with a JSON verdict for CI (STP must be closed):

```bash
viaduct ./my-extension.zip --test --test-url https://example.com/ --test-url https://github.com/ --json | jq '.ok, .failures'
```

Strict CI gate, fail the analysis if there is any warning or error:

```bash
viaduct ./my-extension.zip --analyze --strict
```

Fail only on issues introduced since a saved report (the [[GitHub Action]] does this on every pull request):

```bash
viaduct ./my-extension --analyze --json --report viaduct-baseline.json   # once, commit the file
viaduct ./my-extension --analyze --baseline viaduct-baseline.json        # exits 1 only on new blocking issues
```

Stage for Safari's "Add Temporary Extension…" (no Xcode, no build):

```bash
viaduct ./my-extension.crx --temp-load
# then in Safari: Settings → Developer → Add Temporary Extension… → pick the staged folder
```

Iterate on an unpacked extension: restage on every save, then hit Reload in Safari:

```bash
viaduct ./my-extension --temp-load --watch
```

Generate the Xcode project but skip `xcodebuild` (open it yourself):

```bash
viaduct ./my-extension.zip --no-build --open-xcode
```

Add Swift of your own, then pick up a new version of the extension without losing it. Write it in `ViaductNativeHooks.swift` or in files you add to the project; re-running into the same `-o` keeps them:

```bash
viaduct ./my-extension.zip -o MyExt_Safari --no-build
# edit MyExt_Safari/<App>/<App> Extension/ViaductNativeHooks.swift, add files in Xcode
viaduct ./my-extension-v2.zip -o MyExt_Safari --install
```

CI / TestFlight-safe build (clean-copy resources instead of symlinking):

```bash
viaduct ./my-extension.zip --ci
```

Archive for distribution and upload to TestFlight (internal testers), with an explicit build number:

```bash
viaduct ./my-extension --export testflight --upload --build-number 42
# --export developer-id for a Mac app you hand out yourself (notarize it afterwards)
```

Build, sign with an auto-detected Apple team, and install to Safari (persists across restarts):

```bash
viaduct ./my-extension.zip --install --team auto
# (plain --install also auto-detects the team; use an explicit ID to pin it: --team A1B2C3D4E5)
```

Verify the install actually registered and is enabled:

```bash
viaduct ./my-extension.zip --install --team auto --verify
```

Batch-convert several extensions in one run:

```bash
viaduct ext-a.zip ext-b.crx ./ext-c-unpacked
```

Build for a paired iPhone or iPad, sign with the detected team, install, and confirm the app landed:

```bash
viaduct ./my-extension.zip --platforms ios --install --verify
viaduct ./my-extension.zip --platforms ios --install --device "My iPhone"   # several paired devices
```

Write a signed `.ipa`, or an unsigned one to sign yourself:

```bash
viaduct ./my-extension.zip --platforms ios --ipa ~/Desktop/MyExtension.ipa
viaduct ./my-extension.zip --platforms ios --ipa MyExtension.ipa --unsigned
```

Uninstall a previously installed app:

```bash
viaduct --uninstall "My Extension"
# add --install-dir if you installed somewhere other than ~/Applications
```

Check your local toolchain and list what's registered:

```bash
viaduct --doctor
viaduct --list
```

## See also

- [[Conversion Pipeline]], how an input becomes a staged/built Safari extension.
- [[Analyzer]], the issue checks behind `--analyze` and the blocking-vs-warning model.
- [[GitHub Action]], `--analyze --baseline` on every pull request.
- [[Build and Install]], Xcode project generation, signing, and Safari registration (`--install`, `--team`, `--verify`).
- [[Runtime Shim]], the compatibility shim injected unless `--no-shim`.
- [[Limitations and FAQ]], Safari-specific constraints (e.g. the 4-shortcut `commands` cap `d3fcb9a`, stripped permission tokens `774d0a8`).
