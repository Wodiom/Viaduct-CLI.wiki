# Conversion Pipeline

`src/convert.ts` is the **orchestrator**. Its single exported function, `convert(opts)`, runs the entire Chrome-extension → Safari-Web-Extension conversion as a **deterministic, ordered pipeline**: every stage runs in a fixed sequence, and the output of one stage feeds the next. There is no plugin system and no conditional reordering: the order below is exactly the order of statements in `convert.ts`.

Two things gate the flow:

- **Blocking errors short-circuit.** After the analysis stages, `countBlocking` (`src/analyze/report.ts`) tallies `error`-severity issues (warnings too under `--strict`). If any exist and `--force` was **not** passed, the run prints the issues and returns early, nothing is staged, no project is built.
- **`--force` bypasses that gate**, converting a known-broken extension anyway.

Everything runs inside a `try/finally` with a scratch temp dir and `SIGINT`/`SIGTERM` handlers, so an interrupt still cleans up.

> **`--analyze` is not a pipeline stage.** It is handled *before* `convert()` in `cli.ts` (`analyzeOnly`): it reports issues and exits without ever entering this pipeline. See [[Analyzer]] and [[CLI Reference]].

Pipeline orchestrator, CLI, reporting, and Safari-18 temp-load landed together in `c212d81`.

---

## Stages, in execution order

Every function named below is called in `convert.ts`. Each stage links to its deep-dive page.

1. **Extract input**: `extractExtension` (`input/extract.ts`).
   Detects the input type by magic bytes and unpacks a `.zip`/`.crx`/`.xpi`/unpacked dir/URL into the scratch dir, returning the extension root. This is the "get files onto disk" step everything else reads from. See [[Input Handling]].

2. **Load manifest**: `loadManifest` + `resolveI18nString` (`manifest/manifest.ts`).
   Parses `manifest.json` (JSONC-tolerant) and resolves the localized extension name for logging/reporting, substituting every `__MSG_<key>__` token in it, wherever it sits in the string (`fe381aa`). See [[Manifest Transform]].

3. **Derive the real Chrome extension id**: `deriveChromeId` (`runtime/oauth-bridge.ts`).
   Computes the extension's true Chrome id from `manifest.key` (base64 CRX public key → SHA-256 → first 16 bytes mapped to `a` through `p`). **Ordering invariant:** this MUST run *before* the manifest transform, because `transformManifest` strips the `key` field, and the OAuth bridge and native handler bake `chrome-extension://<id>` into their templates so pages that read `chrome.runtime.id` keep matching after conversion (`53b8e3c`; id derivation generalized from Claude-specific to any CRX key across `34d4724` → `208eaa6`). See [[OAuth Bridge]].

4. **Analyze manifest + scan code**: `analyzeManifest` (`manifest/manifest.ts`) + `scanExtension` (`analyze/analyze.ts`).
   `analyzeManifest` returns issues, the permission list to strip, and whether a CDP shim is needed; `scanExtension` greps the JS/HTML for unsupported Chrome APIs. Their issues are merged into `result.issues`. It also computes `result.needsWebsiteAccessGrant` because Safari gates every host-match content script behind a per-user "Ask" grant. Severity matters: a degrade-but-works case (blocking `webRequest`) is a `warning`, not an `error`, so it does not abort, `aa89a20`. See [[Analyzer]].

5. **Blocking-error gate**: `countBlocking` / `printIssues` (`analyze/report.ts`).
   If blocking issues exist and `--force` is absent, print and return. **`--force` skips this gate; `--strict` makes warnings count as blocking.**

6. **Guard against input/output overlap**: `realpathSync`-based checks in `convert.ts`.
   Refuses to run if the input extension lives inside the output dir (staging would delete it) or vice-versa (can't copy a dir into itself). An output dir that doesn't exist yet is resolved through its nearest existing ancestor, so an input reached through a symlinked parent (`/tmp` is `/private/tmp`) is still caught; staging copies from the input's real path, and a miss used to copy the extension into itself until the paths got too long (`5b0e00d`). Not a transform, a safety gate before anything destructive. `--clean` wipes the output dir first, all but the Xcode project `<AppName>/` and `viaduct-backups/` (`cleanOutputDir`, stage 25c), and refuses a directory no run wrote, the home folder, or a parent of the home folder or the current directory (`f68d338`, `bdb3805`).

7. **Stage clean assets**: `stageExtension` (`input/stage.ts`).
   Copies the extension from the input's real path into `<output>/staged_extension/` (a **persistent** dir, not scratch, so dev-mode symlinks survive cleanup), dropping dev cruft but keeping every excluded-name file that the manifest (`collectReferencedPaths`) or the extension's own pages, scripts and stylesheets name literally (`2a39c77`, `6b3b65e`). Returns any referenced assets it couldn't stage, which are warned about as `Referenced asset not staged`. This staged dir is the working tree every later stage mutates. See [[Input Handling]].

8. **Source rewrites the shim can't do at runtime**: eleven `input/stage.ts` passes over the staged files, in this order (`idempotentContentScriptGlobals` runs later at stage 11a once the transformed manifest is known; `stripDanglingSourcemaps` and `guardContentScriptReruns` run near the end, stages 19 and 19a):
   - `inlineImmutableEnums`, inline `chrome.scripting.ExecutionWorld.ISOLATED` to its literal (Safari's `chrome.scripting` is a frozen host slot the shim can't extend).
   - `rewriteRuntimeIdUrlMatchers`, strip `runtime.id +` from port-URL regexes (Safari's `runtime.id` is the bundle id, not the URL host, so matchers would never fire).
   - `rewriteExtensionOriginFromRuntimeId`, the origin-equality form of the same idiom: a bundle that rebuilds its own origin as `chrome-extension://${runtime.id}` and compares it to `sender.url` gets the origin from `getURL` instead (MetaMask's popup otherwise times out waiting for its background, `73dc12c`).
   - `rewriteChromeSchemeLiterals`, rewrite hardcoded `chrome-extension:` self-page checks (Safari pages are `safari-web-extension://`). Runs **before** the shim/polyfill are written, whose templates carry `chrome-extension://` on purpose.
   - `rewriteNativeMessagingCalls`, point `runtime.connectNative(` / `runtime.sendNativeMessage(` call sites (also `runtime?.`, `["runtime"].` and optional calls) at the shim's bridge members (`runtime.__viaductConnectNative` / `__viaductSendNativeMessage`), because Safari's own slots can't be overridden from JS (`c00f4aa`). A same-named method on any other receiver is the bundle's own wrapper and stays as written, and a call through a variable holding `runtime` reaches Safari's native slot (`e29b25d`).
   - `rewriteSelfPageExtensionUrls`, turn whole-URL `chrome-extension://${id}/page.html` navigations into `runtime.getURL(...)` (otherwise they open dead tabs in Safari).
   - `rewriteExtensionIdPlaceholderUrls`, fix the scheme on `chrome-extension://__MSG_@@extension_id__/…` URLs in JS, CSS and HTML. Safari fills in the id but keeps the scheme, so an https page blocks the request as insecure content (`053e525`).
   - `rewriteBackgroundContextChecks`, in the background's own scripts only: the converted background page has a `window`, so a bundle that recognizes its background by the *absence* of `window` would decide it is a content script and ignore messages meant for the background (`cd58700`).
   - `guardAncestorOriginsAccess`, guard `location.ancestorOrigins[0]` reads (Safari's is an empty DOMStringList; the trailing string method throws at load → blank popup).
   - `guardGeckoSettingsAccess`, optional-chain `browser_specific_settings.gecko.<x>` reads. viaduct adds a `browser_specific_settings.safari` block, so a container-only guard (`bss && bss.gecko.x`) stops short-circuiting and the read throws at the top level of the background script ([[Safari Quirks]] E3b).
   - `guardLocaleTailMessage`, append a sacrificial message to each `_locales/<locale>/messages.json`, since Safari drops the last entry and the extension would show that raw key (`937da18`). A catalog that starts with a byte-order mark is guarded too, and keeps the mark (`7ffefbd`).

   These edit the source in place because the runtime shim can't touch frozen/exotic Safari slots. See [[Input Handling]].

9. **Derive proxy hosts**: `deriveProxyHosts` (`runtime/shim.ts`), plus `collectStaticHeaderRules` (`manifest/dnr.ts`).
   Computes the backend-host allowlist once, shared by both the shim (next) and the Swift native handler (later); `transformManifest` deep-clones its input so the value stays valid at both points. The static rulesets' `modifyHeaders` rules that can apply to the extension's own requests are read here too, before stage 12 drops them: they go into the shim (next), and the hosts they set a forbidden header for join the allowlist ([[Safari Quirks]] D1a). See [[Runtime Shim]].

10. **Write + inject the compatibility shim**: `writePolyfill`, `writeShim`, `injectShimIntoHtmlPages` (`runtime/shim.ts`).
    Bundles `webextension-polyfill` (gives `browser.*` promises), writes `safari-compat-shim.js` (configured with the Chrome origin, proxy hosts, CDP flag, the side-panel query from `derivePanelWindowQuery` or `--panel-query`, and whether the source worker handled `fetch` per `backgroundHandlesFetch`), and injects both into every extension HTML page. With `--debug`, the shim also gets the debug ring buffer and the token-gated RPC bridge, and the token is written to `debug-rpc.token` in the output dir (`9d1a3f7`). **Ordering invariant:** the shim is written *here*, before the manifest transform, because `transformManifest` **prepends `shimFile` to every content script**: so the file must exist and its path be known first. **`--no-shim` skips this entire stage** (`generateShim` is `!--no-shim`). See [[Runtime Shim]].

10a. **Page script (optional)**: `findPageScript` / `injectPageScript` (`runtime/shim.ts`).
    Copies a user-supplied script into the staged extension and loads it in every extension HTML page that is a real document; HTML fragments the extension loads into its pages get neither it nor the shim (`d755c4f`). `--page-script <file>` wins; without it, a file named `<chrome-id>.js` in `~/.viaduct/page-scripts/` (or `$VIADUCT_PAGE_SCRIPTS`) applies, so the fix survives re-conversion (`302bfa7`, `26fa72b`). See [[CLI Reference]].

11. **Transform the manifest**: `transformManifest` (`manifest/manifest.ts`).
    Strips unsupported permissions (from stage 4), rewrites keys for Safari (removes `key`), prepends the shim/polyfill to content scripts, and applies MV3/Safari-version adjustments. Produces the in-memory `transformed` manifest that the remaining stages read and further mutate; it is **not written to disk yet** (see stage 20). Honors `--keep-module` and `--min-safari`. See [[Manifest Transform]].

11a. **Make content-script globals re-injection-safe**: `idempotentContentScriptGlobals` (`input/stage.ts`).
    Runs right after `transformManifest` because it needs the finalized `content_scripts` list. Demotes each top-level `const`/`let` to `var` in the files an isolated-world content-script entry references, so Safari's second evaluation of a `document_end`/`all_frames` group into a shared world (about:blank/srcdoc subframes) doesn't throw *"Can't create duplicate variable"* and kill the group. `world:"MAIN"` and non-content-script files are untouched. See [[Input Handling]] / [[Safari Quirks]] (E4).

12. **Neutralize DNR header rules**: `applyDnr` (`manifest/dnr.ts`).
    Rewrites/neutralizes `declarativeNetRequest` rules Safari can't honor (e.g. unsupported header modifications), emitting warnings; the header-rule note counts how many still apply to the extension's own requests through the shim (stage 9) and how many are inert. See [[Manifest Transform]].

13. **Wire the OAuth bridge**: `applyOAuthBridge` (`runtime/oauth-bridge.ts`).
    Injects the identity polyfill and page-bridge scripts and web-accessible-resource entries so a Chrome↔Safari `chrome.identity` OAuth handshake works, baking in the **real Chrome id from stage 3**. **`--no-oauth-bridge` skips it** (guarded by `opts.oauthBridge !== false`), and so does a `service_worker` path that points outside the extension (`ea130ee`). See [[OAuth Bridge]].

14. **Wire the toolbar action**: `wireActionHotkey` then `wireActionClickBridge` (`runtime/shim.ts`).
    Prefers a popover-free in-page hotkey; falls back to a synthetic popup that replays `action.onClicked` only when no hotkey can be wired (Safari doesn't fire `onClicked` on the toolbar button). See [[Runtime Shim]].

14a. **Drop empty reserved commands**: `dropEmptyReservedCommands` (`manifest/manifest.ts`).
    Runs after the action wiring, which reads the declared commands to pick a shortcut. Removes an empty reserved command such as `_execute_action`, which Safari lists as an error and synthesizes on its own (`c22f8b3`).

15. **Service worker → non-persistent background page**: `convertServiceWorkerToBackgroundPage` (`runtime/shim.ts`).
    Converts an MV3 service worker into a **non-persistent** background page, the code sets `manifest.background = { page, persistent: false }`, with the comment quoting Safari's rule *"A manifest_version >= 3 must be non-persistent."* And, **ordering-critical**: it **hoists `importScripts()` targets as classic `<script>` tags** in the generated background HTML, which is CSP-safe where `importScripts` in a Safari background page is not (`fc49074`). The worker itself loads as `<script type="module">` when it has module syntax (an `import`/`export` at a statement start, including straight after a banner comment's `*/`, `ad89dd3`), when webpack chunks need it, or when `background.type: "module"` survived because of `--keep-module` (`69b1cb4`). See [[Runtime Shim]].

    Every path the extension supplies and a stage writes through, a `service_worker`, an `importScripts` target, a `default_popup` for sizing, is resolved by `stagePath` and must stay inside `staged_extension/` (`ea130ee`). One that climbs out is skipped with a `!` warning (`background.service_worker "…" points outside the extension; left the background as declared.`, `importScripts("…") in … points outside the extension; not hoisted.`, `The action popup "…" points outside the extension; left it unsized.`) and is never read or rewritten.

16. **CDP keep-alive**: `wireCdpKeepalive` (`runtime/shim.ts`).
    Only when `chrome.debugger` was detected (`needsCdpShim`): injects a content script that keeps the Safari background loaded during debugger sessions. See [[Runtime Shim]].

17. **Page-world → `world:"MAIN"` content scripts**: `wirePageWorldMainInjection` (`runtime/shim.ts`).
    Re-declares content scripts that inject `<script src=getURL(X)>` into the page as `world:"MAIN"` content scripts (Safari 18.4+ runs those CSP-exempt, unlike page-injected WAR scripts). See [[Runtime Shim]].

17a. **`chrome.userScripts` injector**: `wireUserScriptsContentScript` (`runtime/shim.ts`).
    Safari delivers no navigation events to a converted background page, so a user-scripts registry can't inject from there. This declares a content script that reads the registry from storage and runs the matching scripts (`355ab25`). See [[Runtime Shim]].

18. **Synthesize placeholder icons**: `synthesizePlaceholderIcons` (`input/icons.ts`).
    Generates solid-color PNG icons when the manifest declares none (Xcode/Safari expect icons). See [[Input Handling]].

19. **Strip dangling sourcemaps**: `stripDanglingSourcemaps` (`input/stage.ts`).
    Removes `//# sourceMappingURL=` refs pointing at `.map` files that weren't staged. See [[Input Handling]].

19a. **Guard against repeated injection**: `guardContentScriptReruns` (`input/stage.ts`).
    Safari evaluates a content-script group once per granted origin pattern on the page's host, so every content script, viaduct's own included, is guarded to run once per document (`11b831c`). See [[Safari Quirks]].

19b. **Raise the Safari floor for injected `world:"MAIN"` scripts**: `raiseMinVersionForMainWorld` (`manifest/manifest.ts`).
    Safari ignores a `world:"MAIN"` entry below 18.4, so when stage 17 injected one, `strict_min_version` goes up to 18.4 (with a warning if that overrides `--min-safari`). Entries the extension declared itself are left to the author. Last change before the manifest is written.

20. **Write the manifest + size the popup**: `writeManifest` then `injectPopupSizing` (`manifest/manifest.ts`, `runtime/shim.ts`).
    Now that all in-memory manifest mutations (stages 11 through 19b) are done, the final `transformed` manifest is written to `staged_extension/`. Then the popup HTML is given a height floor, or full height when it's actually a side-panel page (`side_panel` field or a `side[_-]?panel.html` name) that would otherwise collapse in a popover. `result.stagedPath` is set here. See [[Manifest Transform]] / [[Runtime Shim]].

21. **Write the report**: `writeReportFile` (`analyze/report.ts`).
    Emits the Markdown conversion report, `CONVERSION_REPORT.md` (name, version, removed permissions, all issues), into the output dir. See [[Analyzer]].

22. **Optional zip**: `run("ditto", …)`.
    With `--zip`, `ditto -c -k` archives the staged dir's *contents* (so it unpacks straight to `manifest.json`, the shape Safari's temp-load expects).

**--- Terminal branch A: `--temp-load` (stage only, no Xcode) ---**

23a. **Temp-load stop**: `writeTempLoadInstructions` (`build/tempload.ts`).
When `--temp-load` is set (`tempLoadOnly`), the pipeline **stops here**: it writes `SAFARI_LOAD_INSTRUCTIONS.md` next to the staged dir (for Safari 18's "Add Temporary Extension…"), marks success, and returns. No Xcode project, no build, no install. This is the fast iteration path. See [[Build and Install]].

**--- Terminal branch B: full build (default) ---**

23b. **Package into an Xcode project**: `runPackager` (`build/packager.ts`).
Runs `safari-web-extension-packager` on the staged dir, producing the `.xcodeproj`. Returns early on failure. `--ci` sets `copyResources: true` (else dev-mode symlinks). First, `setAsidePreviousProject` (`build/developer-files.ts`) renames a project an earlier run left in `<output>/<AppName>/` to `.<AppName>.previous/`, because the packager's `--force` deletes that directory.

24b. **Patch bundle ids + build version**: `patchProjectBundleIds`, `setBuildVersion` (`build/packager.ts`).
Rewrites the app/appex bundle identifiers to the resolved id and stamps a unique version per build so Safari doesn't serve stale cached shim/background JS.

24c. **Appearance-aware app icon**: `sourceIconFor`, `glyphStats`, `writeAppearanceAwareIcon` (`build/appicon.ts`).
Xcode 26+ only. Writes an Icon Composer `AppIcon.icon` (a single light fill plus the extension's glyph; macOS derives the Dark, Clear and Tinted styles itself) beside the packager's asset catalog and registers it in the project file, so the Dock icon follows Light/Dark Mode instead of the packager's always-white plate. A dark grayscale silhouette is repainted white in Dark Mode. See [[Build and Install]].

Every project patch from 24b on goes through `build/xcproj.ts`, which reads either `project.pbxproj` or the JSON `project.xcproj` that Xcode 27's packager writes instead (`0ae45ba`).

25b. **Native handler / native-messaging broker / downloads writer**: `writeNativeHandler`, plus `grantDownloadsFolder` for `downloads`, and for `nativeMessaging` also `writeAppBroker` + `unsandboxAppTarget` (`build/packager.ts`).
Only when there are proxy hosts (stage 9), the `nativeMessaging` permission, the `downloads` permission (required or optional), or a `ViaductNativeHooks.swift` in the previous project: writes the Swift out-of-process handler in the sandboxed appex, plus `ViaductNativeHooks.swift` beside it the first time, the developer's extension point, which the handler calls for every message that isn't viaduct's. It sets the Chrome origin on backend requests the shim can't; for `downloads` it saves a real file into `~/Downloads`, and the appex is granted that folder (`c45226b`). For native messaging it also adds a loopback broker in the (unsandboxed) container app, with a deterministic port/token derived from the bundle id.

25c. **Carry the developer's files over**: `finishProject` (`build/developer-files.ts`).
Moves the files the developer added to the previous project (anything not in its `.viaduct-files.json` record of what viaduct generated) back into the new one and re-adds them to the targets they were in; the old `ViaductNativeHooks.swift` replaces the fresh no-op. Generated files the developer edited, and Xcode state inside the old `.xcodeproj`, go to `<output>/viaduct-backups/<timestamp>/`. Then it writes the new record and removes `.<AppName>.previous/`. Runs on every packaged conversion, the first one included (which only writes the record). See *Your own native code* in [[Build and Install]].

26b. **Open in Xcode / skip build**: with `--open-xcode`, `run("/usr/bin/open", ["-a", "Xcode", …])` opens the project; **`--no-build`** then returns, printing "Open the project in Xcode to build".

27b. **Build & sign**: `buildXcodeProject` (`build/packager.ts`).
Runs `xcodebuild` (ad-hoc, or team-signed with `--team`), producing the built `.app` and a throwaway DerivedData dir. If the team was auto-detected and the team-signed build fails for a signing reason, it rebuilds ad-hoc and marks the result `signedAdHoc`, so the later checks treat the app as ad-hoc. Returns early on failure. See [[Build and Install]].

28b. **Verify bundle ids**: `verifyBuiltBundleId` (`build/packager.ts`).
Confirms the *compiled* app/appex ids match intent before the bundle moves, aborts if not (Safari would register the wrong extension).

29b. **Pluginkit / unsigned-extension checks**: `pluginkitStatus`, `unsignedExtensionsAllowed` (`build/packager.ts`).
Reports pluginkit state; for builds that ended up ad-hoc (no `--team`, or the ad-hoc fallback above), warns if Safari's "Allow Unsigned Extensions" is off.

30b. **Install (optional) or relocate**: `installToSafari` (`build/installer.ts`).
With **`--install`**, removes a broker LaunchAgent an earlier install left, stops the previous app if it's still running, and moves the product into `~/Applications`; on failure sets `installFailed` so the CLI exits non-zero. Without `--install`, relocates the signed `.app` out of the throwaway DerivedData to a stable path in the output dir. A native-messaging host app needs no install step of its own: the extension starts it on demand and it quits with Safari. See [[Build and Install]].

---

## Visual flow

```text
                          convert.ts — deterministic, ordered

  Extract ─▶ loadManifest ─▶ deriveChromeId ─▶ analyze + scanExtension ─▶ [BLOCKING GATE]
  (input/)   (manifest/)     (oauth-bridge)     (manifest/ + analyze/)     countBlocking>0
                  │            ▲ before key                                 && !--force
                  │            │ is stripped                                     │
                  │            └───────────────────────────────────┐       abort ◀┘ (unless --force)
                  ▼                                                 │
  overlap guard ─▶ stageExtension ─▶ 11 source rewrites ─▶ deriveProxyHosts
  (--clean wipes)   (input/stage)     (enums / runtime.id / origin /   │
                                       scheme / native msg / self-page │
                                       / @@extension_id / bg context / │
                                       ancestorOrigins / gecko / locale)
                                                                       ▼
  writeShim + polyfill + injectShimIntoHtmlPages  ──────────  (skip if --no-shim)
  (runtime/shim)          │
                          ▼
  injectPageScript (--page-script or ~/.viaduct/page-scripts/<chrome-id>.js)
                          │
                          ▼
  transformManifest ─▶ idempotentContentScriptGlobals ─▶ applyDnr ─▶ applyOAuthBridge ─▶ wireAction(hotkey|clickBridge)
  (prepends shim to CS)  (top-level const/let → var        (manifest)  (skip if           (runtime/shim)
   strips `key`           in isolated-world CS files)                   --no-oauth-bridge)      │
                                                                                               ▼
  dropEmptyReservedCommands ─▶ convertServiceWorkerToBackgroundPage ─▶ wireCdpKeepalive ─▶ wirePageWorldMainInjection
                               (→ non-persistent bg page; hoist        (if CDP)            (world:"MAIN")
                                importScripts as classic <script>)                               │
                                                                                                 ▼
                                                                         wireUserScriptsContentScript
                          │
                          ▼
  synthesizePlaceholderIcons ─▶ stripDanglingSourcemaps ─▶ guardContentScriptReruns ─▶ raiseMinVersionForMainWorld
  (input/icons)                 (input/stage)              (input/stage)               (≥ 18.4 if we injected MAIN)
                          │
                          ▼
  writeManifest ─▶ injectPopupSizing ─▶ writeReportFile ─▶ [optional --zip]
  (to staged dir)  (side-panel aware)   (CONVERSION_REPORT.md)
                          │
            ┌─────────────┴──────────────────────────────┐
            ▼ --temp-load                                 ▼ default (full build)
  writeTempLoadInstructions              runPackager ─▶ patchProjectBundleIds + setBuildVersion
  (stage only, NO Xcode)                 (→ .xcodeproj)          │
       return success                    writeAppearanceAwareIcon (Xcode 26+: AppIcon.icon, light/dark plate)
                                                                 │
                                         writeNativeHandler / writeAppBroker (proxy hosts, nativeMessaging, downloads)
                                                                 │  (--no-build → return here)
                                                                 ▼
                                         buildXcodeProject (xcodebuild, ±--team, ad-hoc fallback)
                                                                 ▼
                                         verifyBuiltBundleId ─▶ pluginkit/unsigned checks
                                                                 ▼
                                         --install ? installToSafari (+broker agent)
                                                    : relocate built .app to output dir
```

---

## Terminal branches summary

| Branch | Trigger | What runs | What is skipped |
|---|---|---|---|
| **Temp-load** | `--temp-load` (`tempLoadOnly`) | Stages 1 to 22, then `writeTempLoadInstructions`; returns success | No `runPackager`, no `xcodebuild`, no install, stage dir only |
| **No build** | `--no-build` | Stages 1 to 22 + `runPackager` + bundle-id patch + app icon + native handler; returns | No `buildXcodeProject`, no install |
| **Full build** | default | All build stages through `buildXcodeProject` + `verifyBuiltBundleId`; relocates the built app |, |
| **Install** | `--install` | Full build, then `installToSafari` |, |

---

### See also
[[Architecture]] · [[CLI Reference]] · [[Input Handling]] · [[Manifest Transform]] · [[Analyzer]] · [[Runtime Shim]] · [[OAuth Bridge]] · [[Build and Install]]
