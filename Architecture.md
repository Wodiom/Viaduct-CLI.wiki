# Architecture

> Contributor-facing overview of how viaduct is structured and how a conversion flows through it. For step-by-step depth on each conversion stage, see [[Conversion Pipeline]]. This page is grounded in the current source under `src/`; where the historical design notes drifted from the code, the code wins and the drift is called out.

## What is viaduct

**viaduct** is a macOS-only command-line tool that turns a Chrome extension into a **Safari Web Extension** ready for local development or CI. Given a `.zip`, `.crx`, `.xpi`, an unpacked extension directory, or a Chrome Web Store / direct-download URL, it: extracts the bundle, **analyzes** it for APIs Safari doesn't implement, **stages** a clean copy of the referenced assets, **rewrites the manifest** (strips unsupported permissions, retargets keys, converts the MV3 service worker into a non-persistent background page), **injects a runtime compatibility shim** that backfills or emulates missing `chrome.*` APIs, and then drives Apple's `safari-web-extension-packager` + `xcodebuild` to produce (and optionally install into Safari) a signed host app with an embedded `.appex`. It leans on macOS system binaries throughout, `xcrun`, `xcodebuild`, `ditto`, `pluginkit`, `plutil`, `lsregister`, `osascript`, which is why the package is pinned to `os: ["darwin"]`.

Viaduct.app, the Mac app, runs the same `dist/cli.js` and reads its stdout. Since 2.0 it converts for Safari only. Firefox conversion is a separate tool, [lavaduct](https://github.com/Wodiom/Lavaduct), which the Lavaduct app runs. Up to 1.18.0 this code shipped as `@magicelk235/viaduct`; 1.18.1 to 1.18.3 published it as `@magicelk235/aqueduct` (`a07965f`), with `@magicelk235/viaduct` 2.x as a front end that routed Safari conversions to it; 3.0 merged it back (`6993d92`) and publishes it as `@wodiom/viaduct`.

## Tech stack

| Aspect | Choice |
| --- | --- |
| Language | TypeScript, **ESM** (`"type": "module"`) |
| Runtime deps | **None.** The only dependencies are dev deps: `typescript` and `@types/node` |
| Node | `>=18.11` (`4cee6e2`; uses `node:util` `parseArgs`, `structuredClone`, etc.) |
| Platform | macOS only, `os: ["darwin"]` |
| Package | `@wodiom/viaduct`, license PolyForm-Shield-1.0.0 (version: see [[Release History]]) |
| Binary | `viaduct` → `dist/cli.js` (published `files`: `dist`, `README.md`) |

Near-zero runtime deps is a deliberate stance: everything viaduct needs at runtime is either in the Node stdlib or is a macOS system binary invoked by name. The one third-party asset it ships, `webextension-polyfill`, is vendored as a static file under `src/templates/`, not pulled from npm at runtime.

## Source layout

Source is grouped **by pipeline concern**: five folders (`input/`, `manifest/`, `analyze/`, `runtime/`, `build/`) plus the orchestrator and shared leaves at the `src/` root. This folder grouping was introduced in `a07abde`; before that everything lived flat under `src/`.

```
src/
├── cli.ts            entry point — arg/config parsing, subcommands, calls convert()
├── convert.ts        the orchestrator — runs the whole pipeline in order
├── watch.ts          --watch: watch the source dir, classify changes, re-run convert()
├── types.ts          Manifest, Issue, ConvertOptions, ConvertResult, Platforms, Severity
├── util.ts           run() (child_process), logging (info/ok/warn/fail), moveBundle, commandExists
├── paths.ts          single source of truth for bundled-asset dirs (templates/, runtime/)
├── input/            get files onto disk
│   ├── download.ts     fetch a Web-Store / .crx / .zip URL → local file
│   ├── extract.ts      unzip / crx→zip / xpi, sniff archive kind, find the manifest root
│   ├── stage.ts        copy referenced assets into staged_extension/ + staged-source rewrites
│   └── icons.ts        synthesize placeholder PNG icons when the manifest declares none
├── manifest/         parse + analyze + rewrite the manifest
│   ├── manifest.ts     JSONC parse, i18n resolve, analyze, transform, write
│   ├── compat-data.ts  pure data tables: unsupported/shimmed permissions + APIs
│   └── dnr.ts          neutralize unsupported declarativeNetRequest header rules
├── analyze/          scan for incompatibilities + format the report
│   ├── analyze.ts      walk JS/HTML, flag unsupported chrome.* usage as Issues
│   └── report.ts       severity gating, console printout, Markdown/JSON report file
├── runtime/          the runtime compatibility layer
│   ├── shim.ts                    read/emit the shim, SW→bg conversion, HTML/hotkey wiring
│   ├── oauth-bridge.ts            wire the Chrome↔Safari OAuth / externally_connectable bridge
│   ├── safari-compat-shim.js      the shim itself — a real .js file (~9.2k lines)
│   ├── debug-ring.js              --debug only: ring-buffer logger spliced into the shim
│   ├── debug-rpc.js               --debug only: token-gated RPC bridge spliced into the shim
│   └── debug-logs.ts              read a --debug build's persisted log back (--logs)
├── build/            Xcode project, build, install, verify
│   ├── packager.ts     run the Apple packager, patch bundle ids/version, native handler, xcodebuild
│   ├── xcproj.ts       read/patch the Xcode project file (project.pbxproj, or Xcode 27's JSON project.xcproj)
│   ├── appicon.ts      Icon Composer AppIcon.icon (system derives every icon style) beside the packager's asset catalog
│   ├── developer-files.ts  ViaductNativeHooks.swift, and carrying developer files into a re-run's new project
│   ├── installer.ts    move app → ~/Applications, register with Safari, uninstall, broker agent
│   ├── tempload.ts     write Safari-18 "Add Temporary Extension…" instructions
│   ├── verify.ts       check pluginkit registered/enabled the extension; read back its signature
│   └── ios-device.ts   --platforms ios --install: list paired iPhones/iPads, pick one, install, verify (devicectl)
└── templates/        copied verbatim into output (browser-polyfill + OAuth-bridge scripts)
    ├── browser-polyfill.min.js     webextension-polyfill (browser.* promises everywhere)
    ├── identity-polyfill.js        chrome.identity replacement over the OAuth bridge
    ├── page-bridge.js              page↔extension OAuth handshake (page side)
    ├── page-bridge-cs.js           the content-script half of the page bridge
    ├── viaduct-sw-lifecycle.js     self.serviceWorker state-machine emulation in the bg page
    └── viaduct-cdp-keepalive.js    content script holding the bg page alive during CDP sessions
```

### Root leaves

| File | Responsibility |
| --- | --- |
| `cli.ts` | Entry point (`#!/usr/bin/env node`). Parses argv with `node:util` `parseArgs`, overlays an optional `viaduct.config.json`, validates bundle-id / Safari-version / team-id, dispatches the meta subcommands (`--analyze`, `--doctor`, `--list`, `--uninstall`, `--logs`, `--version`), handles batch runs, calls `convert()` per input, and afterwards checks the signature (`verifySigning`) when team signing was requested and runs `--verify`. |
| `convert.ts` | The orchestrator. A single `convert(opts)` function that runs the full pipeline (see below) inside a scratch dir with SIGINT/SIGTERM cleanup. Owns the blocking-error gate and the input↔output overlap guard. |
| `watch.ts` | `--watch`. Snapshots the source tree (`snapshotTree`, skipping `isIgnored` paths), debounces file events (`createDebouncer`), sorts a diff into content vs. structural (`classifyChanges`), picks restage or full conversion for the run's mode (`planAction`), and calls `convert()` again, with `stageOnly` for a `--no-build` restage. See [[CLI Reference#watch]]. |
| `types.ts` | Shared types only, `Manifest` (a permissive structural shape of `manifest.json`), `Issue`/`Severity`, `ConvertOptions`, `ConvertResult`, `Platforms`. |
| `util.ts` | `run(cmd, args)`, the single `spawnSync` wrapper every subprocess goes through (never throws; maps ENOENT → exit 127). Colorized stderr logging (`info`/`ok`/`warn`/`fail`), `commandExists`, and `moveBundle` (rename with cross-volume `ditto` fallback). |
| `paths.ts` | Exports `TEMPLATE_DIR`, `RUNTIME_DIR`, `PACKAGE_ROOT`, resolved from `import.meta.url` of `paths.ts` itself. Single source of truth so any module, at any folder depth, finds the bundled assets. |

### `input/`

| File | Responsibility |
| --- | --- |
| `download.ts` | `downloadExtension(url)`, recognizes a Chrome Web Store detail URL (`extractStoreId` → `crxEndpoint`) or a direct `.crx`/`.zip` link, follows redirects, and sniffs the payload by magic bytes into a local file. |
| `extract.ts` | `extractExtension(input)`, unzips a `.zip`/`.xpi`, converts a `.crx` to a zip (`crxToZip`, stripping the CRX header and reading its public key), sniffs the archive kind, guards against zip path-escape, and locates the real manifest root. |
| `stage.ts` | `stageExtension(...)` copies only manifest-referenced files into `<output>/staged_extension/`. Also hosts the **staged-source rewrites** `convert.ts` applies to that copy: `inlineImmutableEnums`, `rewriteRuntimeIdUrlMatchers`, `rewriteExtensionOriginFromRuntimeId`, `rewriteChromeSchemeLiterals`, `rewriteNativeMessagingCalls`, `rewriteSelfPageExtensionUrls`, `rewriteExtensionIdPlaceholderUrls`, `rewriteBackgroundContextChecks`, `guardAncestorOriginsAccess`, `guardGeckoSettingsAccess`, and `guardLocaleTailMessage` before shimming; `idempotentContentScriptGlobals` after the manifest transform; `stripDanglingSourcemaps` and `guardContentScriptReruns` near the end. |
| `icons.ts` | `synthesizePlaceholderIcons(...)`, hand-writes solid-color PNGs (its own CRC32 + chunk encoder, no image lib) when the manifest ships no icons, seeded from the app name. |

### `manifest/`

| File | Responsibility |
| --- | --- |
| `manifest.ts` | The manifest engine: `parseJsonc` (comment/trailing-comma tolerant), `loadManifest`, `resolveI18nString` (`__MSG_*__` lookups), `analyzeManifest` (→ issues + `permissionsToRemove` + `needsCdpShim`), `collectReferencedPaths`, `transformManifest` (the actual rewrite), `dropEmptyReservedCommands`, `raiseMinVersionForMainWorld` (lifts `strict_min_version` to 18.4 when the conversion injected a `world:"MAIN"` content script), and `writeManifest`. |
| `compat-data.ts` | Pure data, no logic: `UNSUPPORTED_PERMISSIONS`, `SHIMMED_PERMISSIONS`, and `UNSUPPORTED_APIS`, the tables of what Safari lacks and the per-item remediation notes the analyzer surfaces. Extracted from `manifest.ts` in `3f919d0`; add new unsupported APIs here. |
| `dnr.ts` | `applyDnr(...)`, parses the extension's declarativeNetRequest rule files and neutralizes header-modification rules Safari doesn't honor, returning human-readable notes. |

### `analyze/`

| File | Responsibility |
| --- | --- |
| `analyze.ts` | `scanExtension(...)`, walks the extension's JS/HTML and flags unsupported `chrome.*` usage. Each finding is an `Issue` with a `severity` (`error` / `warning` / `info`) and, when the shim covers it, a `shimmed` flag so the report can reassure rather than alarm. |
| `report.ts` | Turns issues into output: `countBlocking` (the gate `convert.ts` reads), `printIssues` (colorized console verdict), `summarizeManifestChanges`, and `buildReportMarkdown` / `writeReportFile` for the on-disk `.md`/JSON report. |

### `runtime/`

| File | Responsibility |
| --- | --- |
| `shim.ts` | The runtime layer's controller (see [[Runtime Shim]]). `shimSource`/`writeShim` read the `.js` shim and substitute its config placeholder (for `--debug`, they also flip the trace gate and splice in `debug-ring.js` / `debug-rpc.js`); `writePolyfill`, `injectShimIntoHtmlPages`, `injectPageScript`/`findPageScript` (`--page-script`), `injectPopupSizing`, `convertServiceWorkerToBackgroundPage`, `wireActionHotkey`/`wireActionClickBridge`, `wirePageWorldMainInjection`, `wireUserScriptsContentScript`, `wireCdpKeepalive`, `deriveProxyHosts`, `derivePanelWindowQuery`, and `backgroundHandlesFetch` do the wiring. |
| `oauth-bridge.ts` | `deriveChromeId(manifest)` (recovers the real Chrome extension id from the `key`) and `applyOAuthBridge(...)`, drops in the page-bridge templates and bakes the original id in so pages checking `chrome.runtime.id` keep working after conversion. |
| `safari-compat-shim.js` | The shim itself, see the invariants below. |
| `debug-ring.js` | Never staged as its own file. For a `--debug` conversion, `shimSource` splices it into the shim; it persists trace entries to `storage.local` under `__viaduct_debug_log__`, capped at the last 2000. |
| `debug-rpc.js` | Also `--debug` only and spliced into the shim. A token-gated bridge that lets an ordinary web page drive the converted extension through one of its content scripts. The token is minted per conversion and written to `debug-rpc.token` in the output dir. |
| `debug-logs.ts` | `readDebugLog` / `formatDebugLog`: find the installed extension's `LocalStorage.db` (Safari or Safari Technology Preview) and print the persisted `__viaduct_debug_log__` entries. Backs `--logs`. |

### `build/`

| File | Responsibility |
| --- | --- |
| `packager.ts` | Wraps Apple's toolchain: `runPackager` (invokes `safari-web-extension-packager`), `patchProjectBundleIds`, `setBuildVersion`, `writeNativeHandler` / `writeAppBroker` / `unsandboxAppTarget` / `grantDownloadsFolder` (the native handler: CORS proxy, native-messaging broker, `chrome.downloads` writer), `buildXcodeProject`, `buildIosApp` / `packageIpa` (the iOS device build and `.ipa`), `verifyBuiltBundleId`, plus toolchain probes (`pluginkitStatus`, `unsignedExtensionsAllowed`, `detectXcodeTeam`, `deriveAppName`, `defaultBundleId`). |
| `xcproj.ts` | `readProjectFile` / `writeProjectFile` plus settings-block helpers (`editSettingsBlocks`, `getSetting`, `setSetting`, `isExtensionBlock`). Xcode 27's packager writes `project.xcproj`, a JSON document with trailing commas, instead of `project.pbxproj`; every patcher in `packager.ts` and `appicon.ts` reads the project through here and handles whichever file it finds (`0ae45ba`). |
| `appicon.ts` | `writeAppearanceAwareIcon(...)` writes an Icon Composer `AppIcon.icon` (one white fill plus the extension's glyph; macOS 27 derives Dark/Clear/Tinted from it) next to every asset catalog and registers it in the project file (pbxproj or xcproj); `sourceIconFor` picks the glyph, `imageSize` sizes it, `glyphStats` / `invertsInDark` decide whether a dark silhouette is repainted white; `xcodeMajorVersion` gates it on Xcode 26+. |
| `developer-files.ts` | `ensureNativeHooks` writes `ViaductNativeHooks.swift` beside the generated handler once and registers it in the handler's targets. `setAsidePreviousProject` / `finishProject` / `settlePreviousProject` carry the files a developer added to the project, and their target membership, across the packager's `--force` wipe on a re-run; `cleanOutputDir` is `--clean`. `readProjectModel` / `registerFiles` read and add file references in either project format. See [[Build and Install]]. |
| `installer.ts` | `installToSafari(...)` moves the built app into `~/Applications` and registers it with LaunchServices/Safari; `uninstallFromSafari`, `listSafariExtensions` / `parsePluginkitList`, and cleanup of the broker LaunchAgent earlier installs wrote (`removeLegacyBrokerAgent`). |
| `tempload.ts` | `writeTempLoadInstructions(...)`, the tiny helper for `--temp-load` (stage-only, no Xcode). |
| `verify.ts` | `verifyInSafari(bundleId)`, reads `pluginkit` to confirm Safari registered and enabled the freshly installed extension (backs `--verify`). `verifySigning` reads the `.appex` signature back with `codesign` so a team-signed run that produced an ad-hoc bundle fails. |
| `ios-device.ts` | `--platforms ios --install`: `listDevices` / `parseDeviceList` read the paired iPhones and iPads (and each reachable one's lock state) from `devicectl`'s JSON, `selectDevice` picks the target or explains on one line why none fits, `installOnDevice` runs `devicectl device install app`, and `verifyOnDevice` backs `--verify` with `devicectl device info apps`. See [[Build and Install]]. |

> **Repo-layout note:** `CLAUDE.md` (the author's architecture writeup this page is derived from) and `reports/` are **gitignored**: kept local, not pushed. So the design doc quoted here does not appear in the public tree; the authoritative record is the source under `src/`. `test/` used to be ignored too, but it has been tracked since `c0cdd48`, because CI runs `npm test` before every publish.

## The conversion pipeline

`convert()` in `src/convert.ts` is the whole flow. It runs everything against a `mkdtempSync` scratch dir, but the **staged extension is written into the output dir** (`<output>/staged_extension/`), not scratch, so dev-mode symlinks survive cleanup. The high-level order:

```
extractExtension                    input/extract.ts   → unpack to scratch, find manifest root
loadManifest                        manifest/manifest  → parse manifest.json (JSONC-tolerant)
deriveChromeId                      runtime/oauth-bridge → real Chrome id (BEFORE `key` is stripped)
analyzeManifest + scanExtension     manifest + analyze → collect Issues, permissionsToRemove, needsCdpShim
countBlocking                       analyze/report     → abort here unless --force (or 0 blockers)
── overlap guard: refuse input-inside-output / output-inside-input ──
stageExtension                      input/stage.ts     → copy referenced assets → staged_extension/
inlineImmutableEnums                input/stage.ts     → chrome.scripting.* enums → literals
rewriteRuntimeIdUrlMatchers         input/stage.ts     → strip `runtime.id +` from port matchers
rewriteExtensionOriginFromRuntimeId input/stage.ts     → `chrome-extension://${runtime.id}` origin checks → getURL origin
rewriteChromeSchemeLiterals         input/stage.ts     → "chrome-extension:" → "safari-web-extension:"
rewriteNativeMessagingCalls         input/stage.ts     → connectNative/sendNativeMessage → the shim's bridge members
rewriteSelfPageExtensionUrls        input/stage.ts     → self-page URLs → runtime.getURL
rewriteExtensionIdPlaceholderUrls   input/stage.ts     → chrome-extension://__MSG_@@extension_id__/… scheme fix (JS/CSS/HTML)
rewriteBackgroundContextChecks      input/stage.ts     → fix "has a window, so not the background" checks
guardAncestorOriginsAccess          input/stage.ts     → guard ancestorOrigins[0] reads
guardGeckoSettingsAccess            input/stage.ts     → optional-chain browser_specific_settings.gecko reads
guardLocaleTailMessage              input/stage.ts     → sacrificial last message in each _locales catalog
deriveProxyHosts                    runtime/shim.ts    → hosts the shim/native handler may proxy
writePolyfill + writeShim           runtime/shim.ts    → drop the polyfill + compat shim files (--debug: + ring/RPC)
injectShimIntoHtmlPages             runtime/shim.ts    → prepend shim(+polyfill) into every HTML page
injectPageScript                    runtime/shim.ts    → (--page-script, or ~/.viaduct/page-scripts/<chrome-id>.js)
transformManifest                   manifest/manifest  → strip perms, retarget keys, prepend shim to CS
idempotentContentScriptGlobals      input/stage.ts     → top-level const/let → var in isolated-world CS files
applyDnr                            manifest/dnr.ts    → neutralize unsupported DNR header rules
applyOAuthBridge                    runtime/oauth-bridge → wire Chrome↔Safari OAuth handshake
wireActionHotkey / wireActionClickBridge   runtime/shim → make the toolbar action reachable
dropEmptyReservedCommands           manifest/manifest  → drop an empty reserved command Safari flags
convertServiceWorkerToBackgroundPage runtime/shim.ts   → SW → non-persistent background page, hoist importScripts
wireCdpKeepalive                    runtime/shim.ts    → (if chrome.debugger) keep bg page alive
wirePageWorldMainInjection          runtime/shim.ts    → CSP-blocked page-world scripts → world:"MAIN"
wireUserScriptsContentScript        runtime/shim.ts    → (chrome.userScripts) content script that runs the registry
synthesizePlaceholderIcons          input/icons.ts     → placeholder PNGs if none
stripDanglingSourcemaps             input/stage.ts     → drop broken //# sourceMappingURL refs
guardContentScriptReruns            input/stage.ts     → run each content script once per document
raiseMinVersionForMainWorld         manifest/manifest  → strict_min_version ≥ 18.4 if we injected world:"MAIN"
writeManifest + injectPopupSizing   manifest + runtime → write manifest.json, size the popup/side panel
writeReportFile                     analyze/report.ts  → <output>/CONVERSION_REPORT.md
── if --temp-load: writeTempLoadInstructions and STOP ──
setAsidePreviousProject             build/developer-files → move an earlier run's project out of the packager's way
runPackager                         build/packager.ts  → safari-web-extension-packager → .xcodeproj
patchProjectBundleIds + setBuildVersion   build/packager → unique bundle ids + per-build version
writeAppearanceAwareIcon            build/appicon.ts   → (Xcode 26+) AppIcon.icon that follows Light/Dark Mode
writeNativeHandler / writeAppBroker build/packager.ts  → (if proxy hosts, nativeMessaging, downloads, or earlier hooks) + ViaductNativeHooks.swift
finishProject                       build/developer-files → developer files back with their targets, edits saved, record written
── if --no-build: STOP with the project ──
buildXcodeProject → verifyBuiltBundleId   build/packager → xcodebuild, then confirm compiled ids
── if --install: installToSafari, else moveBundle to a stable path ──
```

Each stage is documented in depth on the **[[Conversion Pipeline]]** page; per-area detail lives in [[Manifest Transform]], [[Analyzer]], [[Runtime Shim]], [[Input Handling]], and [[Build and Install]]. The CLI surface (flags, subcommands, config file) is in [[CLI Reference]].

> **Drift from the historical doc.** The removed `CLAUDE.md` design notes list a shorter pipeline than the current code. The current code adds several staged-source rewrite passes (the `input/stage.ts` `rewrite*`/`inline*`/`guard*` group), the page-script, hotkey, main-world and user-scripts wiring steps, and the Safari-floor bump shown above. `convertServiceWorkerToBackgroundPage` emits a **non-persistent** background page (`{ page, persistent: false }`, `src/runtime/shim.ts`, the code comment there quotes Safari's rule: *"A manifest_version >= 3 must be non-persistent"*), which matches the design notes. (The progress line `convert.ts` prints for this step says "persistent background page"; the manifest it writes is non-persistent.) Trust the code order above.

## Key architectural decisions & invariants

These are the load-bearing conventions. Breaking one tends to fail silently (a dead content script, a stale install, a 404 asset), so they're worth internalizing before touching the pipeline.

- **The shim is a real `.js` file, not TypeScript.** `src/runtime/safari-compat-shim.js` (currently ~9.2k lines, the design doc's "~2200" is stale) is authored as plain JavaScript and read verbatim at conversion time. `shimSource()` in `shim.ts` does exact-string `split/join` substitutions and no other processing: the `__C2S_PROXY_CONFIG_JSON__` placeholder always, and for a `--debug` conversion also `var __C2S_DEBUG__ = false;` → `true` plus the `debug-ring.js` / `debug-rpc.js` sources over their marker comments. Reading raw bytes is intentional: it keeps every regex backslash and `$`-reference intact with no template-literal escaping to corrupt them. Edit the `.js` directly. It was extracted out of `shim.ts` into its own file in `2927cdf`.
  - **Cardinal rule:** the shim must **never throw at top level.** It's prepended to every content script and every extension HTML page, and a top-level throw aborts the entire prepended script chain (which reads as "content script not executing"). The config assignment sits above the shim's outer `try` and is itself defended; every patch below feature-detects before touching `chrome.*`. There's a `__C2S_DEBUG__` flag at the top for gated diagnostics.

- **Bundled asset paths resolve via `paths.ts`, relative to the dist root.** `paths.ts` derives `ROOT` from `import.meta.url` of `paths.ts` itself, then exports `TEMPLATE_DIR = ROOT/templates` and `RUNTIME_DIR = ROOT/runtime`. Because `paths.js` compiles to the **dist root**, any importer at any depth (`dist/runtime/`, `dist/build/`, …) finds the assets. **Don't re-derive asset dirs from `import.meta.url` in individual modules**: go through `paths.ts`.

- **ESM imports use the `.js` extension, even from `.ts` sources.** Every relative import is written `from "./util.js"`, `from "./manifest/manifest.js"`, etc., never `.ts`, never extensionless. This is required for the compiled ESM output to resolve at runtime under Node.

- **Tests import from `dist/`, so build first.** The test suite imports the compiled modules (`../dist/analyze/analyze.js`), which is why `npm test` is `npm run build && node --test …`. Anything run against `dist/`, the tests and the CLI alike, needs a fresh build. (`test/` is tracked, and the publish workflow runs `npm test` before `npm publish`.)

- **System binaries are invoked by name via `util.run()`.** There is one `spawnSync` wrapper (`util.ts` `run`), and every external command, `xcrun`, `xcodebuild`, `ditto`, `pluginkit`, `plutil`, `osascript`, `which`, goes through it, found on `PATH` (or a fixed absolute path for a few like `lsregister`). `run` never throws on non-zero exit; it returns `{ code, stdout, stderr }` and maps a missing binary to exit 127. `--doctor` probes exactly this set.

## Build model

The whole build is inline Node one-liners in `package.json` `scripts.build`, in order:

1. `rm -rf dist/`, `fs.rmSync('dist', { recursive: true, force: true })`
2. `tsc`, compile `src/**/*.ts` → `dist/`
3. **copy assets**: `fs.cpSync('src/templates', 'dist/templates')` **and** `fs.cpSync('src/runtime', 'dist/runtime')`, so both dirs sit beside the compiled `paths.js` at runtime (this is what makes the `paths.ts` resolution work)
4. `chmod 0o755 dist/cli.js`, make the published binary executable

Related scripts: `typecheck` = `tsc --noEmit`; `test` = build then `node --test test/*.test.js`; `dev` = `tsc --watch`; `prepare`/`prepublishOnly` = `build`. Note the shim `.js` and the `templates/` assets are **not** compiled by `tsc`, they're copied as-is in step 3, which is why the shim can be plain JavaScript.
