# Testing and Debugging

How the converter is tested, how to run the suite, the manifest corpus behind it, `--test` for checking a conversion in a hidden Safari Technology Preview, and the field protocol for debugging a converted extension running live in Safari.

> **The suite is committed.** `test/` used to be gitignored, back when the suite was local-only, and for a while `test/content-blocker.test.js` was the only tracked test. Once CI gated publishing on `npm test`, an ignored suite meant the gate ran whatever happened to be committed (19 of 51 files at that point), so `c0cdd48` *"Track the test suite CI already gates on"* tracked the whole directory. A fresh `git clone` gets every test file. What stays local is `reports/` (per-extension QA notes) and the real extension corpus in `test extensions/`, both gitignored.

---

## Running the tests

```bash
npm test          # build, then run every test in test/ under node:test
npm run typecheck # tsc --noEmit — types only, no build
```

`npm test` is defined as:

```json
"test": "npm run build && node --test test/*.test.js"
```

Two things follow from that definition:

1. **The build is mandatory and runs first.** Every test imports from `dist/`, not from `src/`, e.g. `content-blocker.test.js` does `import { scanExtension } from "../dist/analyze/analyze.js"` and `verify.test.js` does `import { parseEnabled } from "../dist/build/verify.js"`. Running the tests without a fresh build tests **stale compiled output** (or fails outright if `dist/` is missing). `npm test` guards against this by always building; if you invoke the runner directly, build yourself first. This is the same **"always build before running `dist/` or the tests"** rule that governs the CLI (see [[Architecture]] and [[Build and Install]]).
2. **`test/*.test.js` is a shell glob, not a runner feature.** Your shell expands it to the file list that `node --test` receives. The runner is Node's built-in [`node:test`](https://nodejs.org/api/test.html), no Jest, Mocha, Vitest, or other dependency. Tests use `node:test`'s `test()` and `node:assert/strict`; several build a temp dir under `os.tmpdir()`, write a `manifest.json`, run the real pipeline function against it, and clean up in a `finally`.

`npm run typecheck` runs `tsc --noEmit` and is the fast "did I break the types" check, it does not emit `dist/` and does not run any test.

CI runs the same steps. The *Conversion regression* workflow (`.github/workflows/conversion-regression.yml`) runs on every push to `main` and every pull request. Its *Build, typecheck, test* job installs, typechecks and builds on Node 24, then runs `node --test test/*.test.js` against that build on Node 18.20, 20 and 24, the engines floor, the Node Viaduct.app bundles, and current, the way the published `dist/` runs (`4015cce`). Its *Corpus analyze* job checks the runner's Xcode, `xcodebuild` and `safari-web-extension-packager` (`d0321f6`), then builds and runs `--analyze --json` over two synthesized extensions, one MV2 and one MV3, failing if either stops being convertible or reports a blocking issue. *Publish to npm* (`.github/workflows/publish.yml`) stops with an error unless the release tag is `v<package.json version>` (`bc7647a`), and runs `npm test` again before it publishes. The release steps in `docs/guide.md` end, on a promotion to `latest` only, by moving the [[GitHub Action]]'s `v3` tag to the release (`9ee70b8`).

*Publish to npm* authenticates through npm's trusted publishing (OIDC, `id-token: write`) rather than a stored token, so the package's settings on npmjs.com list a trusted publisher: GitHub Actions, `Wodiom/Viaduct-CLI`, workflow `publish.yml`. npm only lets a trusted publisher be added to a package that already exists, so the first `@wodiom/viaduct` version, 3.0.0, is published by hand and the publisher is added after that. Every later release goes through the workflow.

---

## The test suite

`test/` holds **225 `*.test.js` files, about 940 `test(...)` cases in total**. Most are named after the behavior they pin (`tabs-get-current-non-tab.test.js`, `dnr-partial-rules.test.js`). The tables below are a selection, grouped by the subsystem each exercises:

### Runtime shim, messaging, actions, injection

| File | Covers |
|---|---|
| `action-click-bridge.test.js` | `chrome.action`/`browserAction` click → popup/handler bridge |
| `action-hotkey.test.js` | keyboard-command → action dispatch |
| `action-popup-autowire.test.js` | auto-wiring a declared `default_popup` when the extension expects a click event |
| `sendmessage-relay-scope.test.js` | `runtime.sendMessage` relay targeting / scope correctness |
| `sender-url-normalize.test.js` | normalizing `sender.url` / `sender.origin` (the UUID-case-mismatch class of bug) |
| `ancestor-origins-guard.test.js` | guarding `location.ancestorOrigins` access on Safari |
| `page-world-inject.test.js` | MAIN-world vs isolated-world script injection |
| `color-scheme-inject.test.js` | `prefers-color-scheme` injection into pages |
| `self-page-url-rewrite.test.js` | rewriting the extension's own page URLs |
| `offscreen-response.test.js` | offscreen-document request/response emulation |
| `native-messaging-handler.test.js` | native-messaging host handshake / message handling |
| `xhr-proxy.test.js` | the XHR/fetch proxying path; its fake XHR models WebKit's `dispatchEvent`, which runs `on<type>` and the added listeners and doesn't let a throwing listener propagate (`c39c1aa`) |
| `xhr-proxy-handlers-fire-once.test.js`, `xhr-proxy-abort.test.js` | each proxied XHR handler fires once; `abort()` fires `readystatechange`/`abort`/`loadend`, ends UNSENT and cancels the fetch ([[Safari Quirks]] D6) |
| `relay-unanswered-heartbeat-stops.test.js`, `relay-sendmessage-extension-id.test.js` | the storage relay's heartbeat ends with the sender's request; `sendMessage(extensionId, message)` relays the message |
| `connect-partner-disconnect.test.js`, `internal-message-hidden.test.js`, `storage-internal-keys-hidden.test.js` | a background disconnect reaches `onDisconnect` after the 500 ms early window; shim messages and `__c2s`/`__viaduct` storage keys never reach the extension |
| `cookies-onchanged-listener-identity.test.js`, `lasterror-cleared-after-callback.test.js`, `windows-create-callback-on-reject.test.js`, `create-retry-keeps-callback.test.js` | listener identity through the null guard; `runtime.lastError` set for one callback only; callbacks that still run after a rejection or a no-callback retry |
| `bookmarks-move-into-descendant.test.js`, `readinglist-cross-context.test.js`, `tabgroups-new-group-window.test.js`, `tabs-query-active-fallback-scope.test.js` | Chrome's `bookmarks.move` refusals; reading-list writes from two contexts; a new group's window; the active-tab retry limited to the popover's plain query |
| `userscripts-publish-newest-wins.test.js`, `nav-report-needs-webnavigation.test.js`, `background-page-any-name.test.js`, `dnr-own-request-tab-none.test.js` | newest `userScripts` publish wins; nav reports gated on `webNavigation`; an MV2 background page by any name; own-request header rules with `tabIds: [-1]` |
| `mv2-background-shim.test.js` | MV2 background-page shim behavior |
| `webpack-chunk-preregister.test.js` | pre-registering webpack chunk loaders so bundles resolve on Safari |

### Manifest transform & analysis

| File | Covers |
|---|---|
| `content-blocker.test.js` | `scanExtension` firing the `content-blocker` issue on uBO-shaped MV2 blocking-webRequest manifests |
| `menus-ftp-pattern.test.js` | `menus`/`contextMenus` URL-pattern handling incl. `ftp:` |
| `command-shortcut-cap.test.js` | capping/validating declared command shortcuts |
| `dynamic-url-strip.test.js` | stripping unsupported dynamic-URL constructs |
| `scheme-rewrite.test.js` | URL-scheme rewriting in the manifest |
| `empty-content-scripts.test.js` | handling an empty/absent `content_scripts` array |
| `derive-app-name.test.js` | deriving the Safari app name from the extension |

### Build / packaging / CDP

| File | Covers |
|---|---|
| `verify.test.js` | `parseEnabled`, reading `pluginkit -mv` election columns (`+`/`-`/`!`/`=`/`?`/blank) to tell if the `.appex` is enabled (largest file, 24 cases) |
| `detect-xcode-team.test.js` | `detectXcodeTeam` against stub `defaults` / `security` / `openssl` and a temp `HOME`: every preference key/domain and profile layout, plus the rule that a profile alone never nominates a team (issue #15) |
| `xcodebuild-signing-failure.test.js` | `xcodebuildDiagnostics` over the real stdout/stderr split, and the ad-hoc retry: a detected team that cannot sign falls back, a team named with `--team` does not |
| `ios-device-list.test.js` | `parseDeviceList`, `parseLockState`, `devicectlError` and `parseInstalledApp` over real `devicectl` JSON (`test/fixtures/devicectl/`, identifiers replaced): simulators and non-iOS devices dropped, the deprecated-field fallback, reachable vs. `unavailable`, the error chain of a locked-device install |
| `ios-device-select.test.js` | `selectDevice` (one usable device, none, several, `--device` by name/UDID/identifier, locked or unreachable targets), and the CLI end to end with `devicectl` and the team sources stubbed on `PATH`: the one-line `✗` candidate list, and no team stopping the run before any device lookup or build |
| `ios-flag-validation.test.js` | every `--device` / `--ipa` / `--unsigned` combination that exits `2`, and `--platforms ios --install` no longer being refused |
| `cancel-stops-xcodebuild.test.js` | `SIGTERM` and `SIGINT` during a (stubbed) `xcodebuild` stop it at once, exit `130`, and remove the build's DerivedData and the conversion's scratch dir; before, the signal waited for the build to finish. A `SIGHUP` cancels the same way, with the same cleanup (`6df8c8f`) |
| `cancel-stops-devicectl.test.js` | the same for a `devicectl` call that hangs in `--doctor`, outside any conversion |
| `cdp-manifest.test.js` | Chrome DevTools Protocol manifest path |
| `cdp-debugger.test.js` | CDP debugger integration (19 cases) |

### Parsing / codegen primitives

| File | Covers |
|---|---|
| `balanced-paren.test.js` | balanced-parenthesis / brace scanning used by the code transforms |

> `content-blocker.test.js` is representative of the house style: `node:test` + `node:assert/strict`, a temp-dir helper that writes a manifest and runs the real `dist/` function, no mocking framework. Add a test for any non-trivial logic change, the suite is the regression net for the 50+ real extensions the project converts.

---

## The corpus

The suite is backed by a **manifest corpus**: a large set of real Chrome extensions the conversion logic is stress-tested against.

There used to be an `npm run corpus` script for it (`npm run build && node scripts/corpus.mjs`). `package.json` no longer has one: the `scripts/` directory that held `corpus.mjs` was removed from the repo (commit `7f971ad` *"chore: remove scripts/ and docs/ dirs"*), and the real extensions live in a `test extensions/` directory that is gitignored (*"Local test-extension corpus (large binaries; not source)"*). So a corpus run is a maintainer-machine workflow, not something a clone can do. CI's *Corpus analyze* job is the stand-in, with two synthesized extensions in place of the real ones. The `test/` suite is the durable, committed regression net distilled from what the corpus runs surfaced.

**Where the tests came from.** The suite and CI gate were added in commit **`0dd9519`** *"test: add test suite + CI gate; fix bugs found by corpus run"*, the tests exist to lock in bugs the corpus run had just exposed. Coverage was then grown file by file:

- `6080770`, `defaultBundleId` / Safari-registration bundle-id path
- `78976ab`, `applyDnr` error paths + Safari rule-limit warnings
- `5beb49b`, pin `deriveChromeId` against Chrome's extension-id algorithm
- `748a9eb`, `extract.ts`: CRX3 parsing, folder unwrap, zip-slip guard, error paths
- `2cc6c34`, `scanExtension`: API/URL/file/icon/i18n detections + no-false-positive guard
- `1156251`, `analyzeManifest`: CSP remote-script + MV3 host-misplacement detection
- `7e8477d`, `applyDnr`: `modifyHeaders` dropping, missing-file notes, keyless-id fallback
- `b8d8c31`, icon PNG synthesis (was untested)

**How the bugs were found, the multi-agent bug-hunt.** The project's QA method is a repeated multi-agent audit: many agents read the codebase and cross-reference it against the real-world corpus, and each pass lands as a batch fix. The commit log is full of them, `fix: 28 bugs from multi-agent bug hunt (shim semantics, manifest, OAuth, analyze)`, `fix: 13 bugs from multi-agent bug hunt (iOS build, crashes, OAuth, codegen)`, `fix: 22 issues from multi-agent bug hunt (runtime, CLI, analyze accuracy)`, `fix: 8 more shim runtime gaps found via real-world corpus cross-reference`, and several `deep multi-agent audit` rounds. That process is what produced both the bug fixes and the regression tests that pin them.

---

<a id="fastest-way-to-iterate"></a>
## The fastest way to iterate

Point viaduct at the unpacked folder you edit and let it watch:

```bash
viaduct ./my-extension --temp-load --watch          # restage only; Reload in Safari
viaduct ./my-extension --watch --install --team auto --no-safari-restart   # rebuild + reinstall
```

The staged folder is a transformed copy of the source (rewrites, guards, the shim), and an installed app's appex is a copy of that, so no edit reaches Safari on its own. `--watch` re-runs the cheapest stage that gets it there, 300 ms after a burst of saves settles:

- **`--temp-load`**: every change restages `<output>/staged_extension/` in well under a second. Click **Reload** on the temporary extension in Safari → Settings → Extensions. Add it once per Safari launch.
- **`--no-build`**: a content edit restages; a new or deleted file or a manifest edit also regenerates the Xcode project. Build and run in Xcode.
- **a build**: every change is a full conversion and rebuild, about 20 s for a small extension. With `--install` the app is replaced, which reloads the extension in Safari; no Safari quit and no host-app window on re-runs.

An edit saved while the first conversion is still running is picked up as soon as the watch starts (`a9759f9`). A failing re-run (a half-saved `manifest.json`, a blocking issue) prints the error and keeps watching. Ctrl-C exits `130`, and so do SIGTERM and SIGHUP. Full rules, including what is ignored and what counts as structural, are in [[CLI Reference#watch]].

A `--debug` build doesn't change the reload step: `runtime.reload()` through the RPC bridge restarts the extension with the resources Safari already read, so it can't pick up an edit (see [[CLI Reference#watch]]).

---

## Live-Safari debug protocol

When a converted extension misbehaves **in Safari**, the failure is usually a Safari platform quirk the shim hasn't handled, not a plain logic bug, and Safari's error surface is misleading. Follow this protocol (it is the authoritative process from the project's historical `CLAUDE.md`):

1. **Do not guess from pasted console errors.** They are frequently **stale or symptoms, not causes.** Treat any console dump as a lead to verify, never as the diagnosis. Diagnose from live evidence instead.

2. **Drive diagnostics from the background-page console.** The **background-page console is reliable; the popup/popover console relay is flaky** and will mislead you. Open **Safari → Develop → Web Extension Background Pages** and work from there.

3. **Convert with `--debug` to capture structured state.** The shim's diagnostic traces are gated behind `__C2S_DEBUG__` (top of `src/runtime/safari-compat-shim.js`, `var __C2S_DEBUG__ = false;`; the tracer reads `DBG = (typeof __C2S_DEBUG__ !== "undefined") && __C2S_DEBUG__` and stays silent otherwise). `viaduct <input> --debug` flips that gate at staging time and splices in a persistent ring-buffer logger, so every gated trace reaches both the Inspector console **and** `storage.local` under `__viaduct_debug_log__` — see [The --debug build](#the-debug-build) below for reading it back. No hand-edited source, no custom build; a plain re-convert without the flag ships a shim with no trace or ring-buffer path at all. See [[Runtime Shim]] for the gate and the traced sections.

4. **Trace the failing flow link by link, not the end symptom.** Chain it out: outcome → did the request reach the background port → did the background post a reply → is the privileged flag set → what are the *exact string values* being compared. Each link narrows the cause to a single fact instead of a vague symptom.

5. **Reproduce the suspected Safari behavior in a Node `vm` context and prove the fix locally first.** Safari's native namespaces (`chrome`/`browser` and members like `chrome.scripting`) are **frozen / immutable / exotic** in ways a plain object mock will not reveal. Recreate the real conditions in a `vm` context using `Object.freeze`, accessor/getter descriptors, live globals, and case-mismatched origins, and confirm the fix there before you reinstall. This is exactly what several shim tests do.

6. **Reinstall cleanly, then verify the new shim actually shipped.** A stale install is a common false *"the fix didn't work."*
   ```bash
   node dist/cli.js --uninstall <App>
   rm -rf <App>_Safari      # stale output dir → ENOTEMPTY on the next build
   node dist/cli.js <input> --install --force --clean
   ```
   Then **quit and reopen Safari** before retesting. Confirm the freshly built shim reached the installed bundle by grepping a marker in the appex's copy, `grep <marker> …/Contents/Resources/safari-compat-shim.js`. See [[CLI Reference]] for `--uninstall` / `--install` / `--force` / `--clean` (and `--doctor` for environment checks) and [[Build and Install]] for the reinstall/verify flow.

7. **Distinguish shim-fixable from platform limits.** Some failures are Safari or extension-internal, **not converter bugs**: **WebAuthn / passkey RPID mismatches, WASM-SDK chunk loaders, and webfont CSP refusals.** Document them and move on; don't chase them as if the shim could fix them.

8. **After the session, write it up.** Record a per-extension report and keep [[Tested Extensions]] current (see below); the README's *Tested extensions* section links there.


<a id="the-debug-build"></a>
### The --debug build and its persistent log

`viaduct <input> --debug` stages the shim with tracing on and a ring buffer that survives the very teardowns the console cannot: entries are `{ t, ctx, msg }` (epoch-ms timestamp, a `background`/`content`/`page` context label, the trace line), batched behind a ~1 s timer so logging never hammers `storage.local`, and capped at the **last 2000** under the reserved key `__viaduct_debug_log__` (same naming convention as `__viaduct_bookmarks__`). The writer swallows every failure — a broken storage backend costs log entries, never the extension. It also tees the two failure channels the console would otherwise own: an uncaught `error` and an `unhandledrejection` in the host script land in the ring as `[uncaught] <message> @<file>:<line>:<col>` / `[unhandled rejection] <reason>`. That is how the Bypass Paywalls Clean case was found — a top-level throw in its background script had silently killed every statement after it, including all DNR registration. The debug emit also sets the `__C2S_DEBUG` global, so the OAuth-bridge templates' call-time diagnostics ([below](#the-oauth-bridge-reports-its-own-hops)) light up in every context the shim reaches without a console visit. (`world:"MAIN"` page scripts don't load the shim, so `page-bridge.js` still needs the manual `window.__C2S_DEBUG = true`.)

Two ways to read the log back:

**From outside Safari** — the same on-disk store the auth log lives in (see [below](#every-auth-flow-leaves-a-record-you-can-read-afterwards)):

```bash
viaduct --logs <app-or-bundle-id>     # e.g. viaduct --logs "TWP Translate Web Pages"
```

prints one line per entry (`ISO time [context] message`), matching `<name>` case- and punctuation-insensitively against the storage directories under `~/Library/Containers/com.apple.Safari/Data/Library/WebKit/WebExtensions/Default/` **and** the same layout in Safari Technology Preview's container (`com.apple.SafariTechnologyPreview`). When the extension has storage in both browsers, the one written most recently wins, which is the one being exercised. It snapshots the SQLite WAL trio to a scratch dir and queries read-only, so Safari can stay open.

Besides the two uncaught channels, the ring tees **`console.error` and `console.warn`** from every context: an extension's own caught failures usually end there, and a popover's or a suspended background's console is as unreachable as the rest. They land as `[console.error] …` / `[console.warn] …`; the shim's own `dbg()` uses `console.log` and is not duplicated.

**From any extension console you can reach** (including the popup's, when the background console is the thing you can't get at):

```js
chrome.storage.local.get("__viaduct_debug_log__", r => {
  const log = r.__viaduct_debug_log__ || [];
  console.log(log.map(e => `${new Date(e.t).toISOString()} [${e.ctx}] ${e.msg}`).join("\n"));
});
```

Each context also keeps its last 500 entries in memory, on the non-enumerable global `__viaductDebugRecent` (`get self.__viaductDebugRecent` over the [RPC bridge](#the-debug-rpc-bridge)). The stored copy is a read-merge-write of one key from every context, so two contexts flushing at once can drop one's batch: a background's top-level throw went missing from it while a content script flushed in the same second. `--test` reads both.

A `--debug` build is a diagnostic artifact: it logs request URLs and trace state a shipped extension must not. Convert again without the flag before distributing anything.

<a id="the-debug-rpc-bridge"></a>
### Driving a converted extension without touching Safari: the --debug RPC bridge

Safari refuses a top-level navigation to a `safari-web-extension://` page it did not start itself, AppleScript's `do JavaScript` reaches ordinary tabs only, and the popover console is unreliable. The one surface an outside script can always reach is a web page the extension has a content script on. So a `--debug` build also carries a small RPC bridge (`src/runtime/debug-rpc.js`, spliced into the shim at the end of the outer `try`): a page posts a request into its content script, the content script forwards it over a `runtime.connect` port named `__viaduct-rpc`, the one extension context whose identity matches `target` answers on its end of the port, and the reply is posted back into the page.

```js
window.postMessage({ __viaduct_rpc: { token, id: "r1", target: "background", op: "call", path: "tabs.query", args: [{}] } }, "*");
window.addEventListener("message", e => { if (e.data.__viaduct_rpc_reply) console.log(e.data.__viaduct_rpc_reply); });
// → { id: "r1", res: { ok: true, ctx: "background", result: [ …tabs… ] } }
```

The token is minted per conversion and written next to the report as `debug-rpc.token`; a request without it is ignored at both hops, so only something that can read that file drives the extension. `target` is `background`, `content` (answered by the content script itself), `page` (any non-background extension page), `any`, or a substring of an extension page's pathname such as `sidepanel.html`. Ops: `ping` (context identity, including whether the global `browser`/`chrome` is still the native namespace, the E15 check), `call {path, args}` (`browser.<path>(...args)`, awaited; an argument of the form `{ $path: "self.browser.runtime" }` passes a live object), `get {path}` (`self.` reads the global), `same {paths}` (identity across the bridge), `describe {path}` (the property descriptor along the prototype chain: how a slot can or cannot be overridden), `watch {path}` (log every dispatch of an event to the ring; remembered in `storage.local` and re-armed when the context boots, since a listener added after boot is not the same thing as one added at boot), `eval {code}` (extension pages' CSP usually refuses it), `fetch {url, init, limit}` (a request issued from that context, with its origin, cookies and CSP, unwrapped to `{status, type, headers, length, body}` since a `Response` would cross the bridge as `{}`; this is how "does a fetch from the extension origin carry the site's session" gets a measured answer, [[Safari Quirks]] E11), and `dom {action, selector, value, limit}` with `exists | count | text | html | attrs | list | click | value` (`value` types into a contenteditable through `execCommand`, so editors see a real edit).

Two things learned driving regular Safari rather than a hidden STP. A shim wrapper that hides the native (the DNR `modifyHeaders` strip, D1) can be bypassed for a measurement through the prototype: WebKit puts namespace operations on the prototype, so `call {path:"declarativeNetRequest.__proto__.updateSessionRules.call", args:[{$path:"declarativeNetRequest"}, {…}]}` reaches the native with the right `this`. And `--logs` then read whichever on-disk store it found first, which after a redeploy could be a stale one (it now takes the store written most recently); `call storage.local.get ["__viaduct_debug_log__"]` from the background reads the live ring either way.

A port, not `sendMessage`: Safari delivers a content script's `sendMessage` to the background and every extension page, and the first context to finish answers for all of them, so a page whose own listeners return `undefined` synchronously (the emulated offscreen document) wins the race against a background that answers with a Promise. Each context gets its own port and a non-matching one stays silent. A fresh port is opened per request because `onConnect` only reaches the contexts alive at connect time. Extension pages can also hop to one another over `sendMessage` (`call runtime.sendMessage {__viaduct_rpc: …}`), where Safari excludes the sender's own page and no undefined reply can race.

Everything in [[Tested Extensions]] for Claude in Chrome 1.0.91 was driven this way in a hidden Safari Technology Preview (`open -g -j`, tabs created through Apple Events, the extension enabled by editing STP's `WebExtensions/Extensions.plist` while it was closed), including the agent's own chat: type into the composer with `dom value`, click *Send*, poll the panel's text, approve its plan. The pair `viaduct --logs` + this bridge replaces the scratch-copy probe below for most questions.

### Two things the RPC bridge can't do for you

The bridge reaches an extension through one of its content scripts. An extension with none (Tab Session Manager, Floccus, Web Scraper, uBlock Origin Lite in Basic mode) has nothing to talk to on a test page, so convert a copy whose manifest adds an empty content script matching the test server, and keep that copy out of any result you report.

DNR rules don't apply on `127.0.0.1` ([[Safari Quirks]] D10). Check a blocking or redirect rule against a public host, and send the RPC calls from a separate tab on the test server: a blocked page has no content script to carry them.

### The errors Safari shows under Settings → Extensions

Safari also keeps its own error list per extension: manifest entries it rejected, and errors from the background page. Those appear in the system log, but only as codes with no message and no extension name:

```
log show --last 2h --style compact --predicate 'process BEGINSWITH "Safari" AND category == "Extensions" AND (eventMessage CONTAINS "Error recorded" OR eventMessage CONTAINS "Exception thrown" OR eventMessage CONTAINS "Promise rejected")'
```

`WKWebExtensionErrorDomain` codes follow `WKWebExtension.h`: 2 resource not found, 4 invalid manifest, 6 invalid manifest entry, 7 invalid DNR entry, 8 invalid background persistence. `WKWebExtensionContextErrorDomain` 7 is a JavaScript error recorded from the background. The `Exception thrown` and `Promise rejected` lines carry the full message for API calls Safari refused, including ones the shim caught.

To get the messages Settings shows, load the built extension through WebKit's public API: `WKWebExtension(resourceBaseURL:)` on the `.appex`'s `Contents/Resources` returns `errors` with readable descriptions. Loading it into a `WKWebExtensionController` and calling `loadBackgroundContent` adds the runtime errors. Grant the context the extension's requested permissions first (`setPermissionStatus(.grantedExplicitly, for:)`); a bare context has none, so every `chrome.storage` read fails and buries the real errors.
### When you can't get at the background console

Step 2 assumes Develop → Web Extension Background Content opens the page you want. Sometimes it doesn't, and a tester who is not sitting next to you will often end up pasting the popup's console instead without either of you noticing: the giveaway is filenames, popup bundles in the output when you asked for the background. Run `location.href` in any inspector to confirm which context you are in before trusting a word of it.

The way through is to stop needing the console. Prepend a probe to the extension's **own** background bundle in a copy of the unpacked input, buffer what it sees in an array, and write that array to `chrome.storage.local` after every entry. Convert that copy instead of the original. Then read the log from whatever console you *can* reach, including the popup's:

```js
chrome.storage.local.get("__viaductBootLog", r => {
  const log = r.__viaductBootLog || [];
  const t0 = log.length ? log[0].t : 0;
  console.log(log.map(e => `+${e.t - t0}ms ${e.kind}: ${e.info}`).join("\n"));
});
```

Timestamps relative to the first entry are what make it worth the trouble, because they place the failure against the background's own boot. Honey's diagnosis turned on three readings of exactly that shape: the bundle ran to completion in 56 ms and threw nothing, so a suspected boot abort was dead; the popup's messages arrived 1.7 s later and were all rejected by one listener returning false, which named the guard; and the tab events the extension was waiting on were registered at 28 ms and never fired once, which named the quirk. Worth wrapping in the probe, all cheap: `window.onerror` and `unhandledrejection`, every `runtime.onMessage` listener the bundle registers along with what it returns and answers, and the `addListener` calls themselves so a silent event is distinguishable from a missing one.

This is `__C2S_DEBUG__`'s trick pointed at the extension rather than the shim, and the same rule applies: the probe lives in a scratch copy of the input and never in a commit.

### The OAuth bridge reports its own hops

The page-to-background bridge is the one flow where every part can be healthy and the user still sees nothing happen, so its templates carry named diagnostics instead of failing quietly. All three read `__C2S_DEBUG` at call time, so `self.__C2S_DEBUG = true` in a background console that is already open, or `window.__C2S_DEBUG = true` on the page, takes effect on the next attempt. No rebuild, no flag flipped in a source file.

What each line tells you:

`[bridge-cs] background answered no wake ping over either transport` means the relay tried `sendMessage` three times and the storage mailbox three times and got nothing back. Delivery is no longer the suspect: the background is not running, or it threw while loading. Open its console. If Develop has no entry for the extension at all, that is the answer.

`[bridge-cs] the page has no chrome.runtime even after injecting page-bridge.js` means the page world never got the bridge. Safari runs `world:"MAIN"` content scripts from 18.4 only, and the `<script>` fallback was refused, almost always by the page's CSP. Confirm from the page console with `chrome.runtime.id`, which should return the extension's Chrome id.

`[idpoly] bridge msg '<type>' accepted by N onMessageExternal listener(s) but none answered` means the message arrived and the extension's own gate refused it. The line carries the origin the listeners were handed, which is usually the whole diagnosis: compare it against whatever the bundle's allow-list expects.

`[idpoly] bridge msg but NO captured onMessageExternal listeners` means the bundle never registered a handler, so look for a throw during its module evaluation.

Silence is also a reading. A tab that is going away suppresses all of the above on purpose, because Safari's *"Tab not found."* rejection means there is no page left to report to (see [[Safari Quirks]] E10).

### Every auth flow leaves a record you can read afterwards

The failures in the silent re-auth path only happen once Safari has torn the background page down, and a Web Inspector attached to that page keeps it alive — so the console cannot observe them without preventing them. `launchWebAuthFlow` therefore appends one entry per attempt to **`__c2sAuthLog`** in `storage.local` (last 20), from every exit including a timeout:

```js
chrome.storage.local.get("__c2sAuthLog", r => console.log(JSON.stringify(r.__c2sAuthLog, null, 1)));
```

Each entry carries `silent`, `ok`, `ms`, the `reason` it ended, and `navs`: the navigations the auth tab reported, as scheme + host + path. No query, no fragment, so the code and the token are never in it. That single field is usually the diagnosis — `"navs": []` on a flow that timed out is Safari having reported no navigation at all ([[Safari Quirks]] E13a), where `["poll https://…/oauth/authorize", "poll https://<id>.chromiumapp.org/"]` is a healthy silent refresh.

You can also read this from outside the browser entirely, which is the only way to watch a cold start: the store is a SQLite file at `~/Library/Containers/com.apple.Safari/Data/Library/WebKit/WebExtensions/Default/<bundle-id> (<team>)/LocalStorage.db`, table `extension_storage`. Safari's own `~/Library/Safari/History.db` is a useful second witness — an `oauth/authorize` visit carrying `prompt=none` is a silent attempt, and its absence after a relaunch is how you confirm no re-auth was needed.

### Verifying a storage quirk without the extension that hit it

A quirk fix that lives in the shim can usually be proven against a **purpose-built probe extension** instead of the extension that surfaced it — which matters when the original needs a paid account to reach the broken state. The 1.11.7 session fixes (E14/E14a) were verified this way: a four-file MV3 probe whose background reads `storage.session` on every boot, writes a token on the first one, and opens its own extension page in a background tab so a non-background context reads the same key — the exact shape of a panel reading state the background owns. Both contexts POST what they saw to `http://127.0.0.1:8765` with a `text/plain` body; a permissive CORS response is enough, no `host_permissions` needed, so the probe adds no permission prompts. Quit Safari, relaunch, and the second boot's report tells you whether the store survived.

Two pieces make the loop fully headless, useful when the machine is remote or the screen is locked so the Settings UI cannot be clicked:

- `pluginkit -e use -i <bundle-id>.Extension` records the election, but Safari's own on/off state lives in `~/Library/Containers/com.apple.Safari/Data/Library/Safari/WebExtensions/Extensions.plist`, keyed `"<bundle-id>.Extension (<team>)"`. With Safari quit, set `Enabled` to true there (plistlib; the file is binary and holds dates PlistBuddy chokes on), relaunch Safari, and the extension runs — permissions the manifest declares are already listed as granted.
- Sign with `--team auto`. An unsigned install needs the session-scoped unsigned toggle, which resets on exactly the Safari relaunch the test needs to perform.

---

<a id="testing-a-conversion"></a>
## Testing a conversion in Safari Technology Preview: `--test`

The suite proves the transform; only a browser proves the extension runs. `viaduct <input> --test` does the first pass of that check without anyone clicking through Safari: after the build it loads the extension in a hidden Safari Technology Preview, opens each `--test-url` (default `https://example.com/`, repeatable) and reports:

- whether the background started,
- which `content_scripts` entries injected on each page, against the ones whose `matches`/`exclude_matches`/globs say they should (judged on the tab's final URL, after redirects; a `?` in a match pattern is a literal character, as in Chrome, `dc2f617`),
- uncaught errors and unhandled rejections from the background, extension pages and content scripts,
- `console.error` calls from the extension.

The run exits `1` when the background didn't start, a page didn't load or can't take content scripts at all, an expected entry didn't inject, a content-script file threw, or any extension context had an uncaught error or unhandled rejection. `console.error` calls are listed but don't fail it: extensions log expected conditions (offline, signed out) that way. `--json` prints the same verdict as one object on stdout (`ok`, `failures`, `background`, `pages[].contentScripts[]` with `expected`/`injected`/`threw`, `errors`, `consoleErrors`, `unattributedErrors`, plus `extension`, `bundleId`, `app`, `browser`).

Against Dark Reader 4.9.125 (exit `0`):

```
› Testing in Safari Technology Preview 27.0 (22627.1.8.19.1), hidden …
✓ Background started
✓ https://example.com/: injected #0 inject/proxy.js (MAIN); #1 inject/fallback.js, inject/index.js; #2 inject/color-scheme-watcher.js
✓ https://en.wikipedia.org/wiki/Safari_(web_browser): injected #0 inject/proxy.js (MAIN); #1 inject/fallback.js, inject/index.js; #2 inject/color-scheme-watcher.js
› 6 uncaught error(s) with no source the extension can be blamed for (the pages' own scripts, or Safari's message-less "Script error."); not counted.
✓ Test passed in Safari Technology Preview 27.0 (22627.1.8.19.1)
```

Dark Reader passed three of four runs. The fourth failed on a real, intermittent unhandled rejection in its background, `undefined is not an object (evaluating 'trie.regexps')` from `getSitesFixesFor` while answering a tab's first connection. It's Dark Reader's own startup race: its `DOCUMENT_CONNECT` handler awaits `Extension.loadData()`, which loads settings and state but not the site-fix configs, and doesn't wait on `Extension.startBarrier`. A page that connects while `ConfigManager.load()` is still reading `config/*.config` reaches `getDetectorHintsFor` with `DETECTOR_HINTS_INDEX` still undefined. `--test` opens its page as soon as the background answers, which lands inside that window; in real use it's the tabs Safari restores at launch, and those pages don't get styled on that first connection. Nothing in the conversion causes it (it reproduces on builds from before and after the 2026-12-16 fixes), and a fix would belong in Dark Reader.

Bitwarden 2026.5.1 shows what `--test` can't explain by itself. Its background answered `ping` in only 1 of 5 runs, and the persisted ring held no background entries at all. A WebContent process at 85% CPU and a `sample` of it showed why: the main thread never left one microtask checkpoint, so nothing else, including the ring's timed flush, ever ran. Making the ring write each entry straight to storage (a throwaway build) turned up two causes:

1. At boot, Bitwarden's WASM SDK asks for a webpack chunk at top level, before its pre-registered tag has run; fixed in viaduct ([[Safari Quirks]] G2, `0832432`). The background now starts every time.
2. Right after, Bitwarden's own Safari code path takes over. It picks its Safari branch from `navigator.userAgent`, which the shim deliberately leaves truthful in extension pages, and that branch runs a vault-timeout loop, `for(;;) { yield sendMessageToApp("sleep"); … }`, that relies on Bitwarden's own Safari app answering `"sleep"` after a delay. This Chrome build declares `nativeMessaging` only as an optional permission, so `runtime.sendNativeMessage` doesn't exist, the call throws, the loop catches it and goes straight round again without ever yielding. The test page then never loads. That's Bitwarden's Safari build assumptions meeting its Chrome build's manifest; no general shim change fixes it, so Bitwarden needs its own Safari extension.

The Web Inspector couldn't help here: it runs on the same main thread, so neither its console nor its Pause button responds once the loop starts.

Against a fixture whose background and one content script throw at top level and whose other content script calls `console.error` (exit `1`; the harness page counts as a second page for an `<all_urls>` script):

```
› Testing in Safari Technology Preview 27.0 (22627.1.8.19.1), hidden …
✓ Background started
✓ https://example.com/: injected #0 content.js; #2 throws.js
✗ https://example.com/: throws.js (content script #2) threw an uncaught error; Safari hides the message from content scripts, run it with the page's Web Inspector open to see it
✗ Uncaught error in background: Error: smoke fixture: background threw at top level @safari-web-extension://…/background.js:2:64
! 3 console.error call(s) from the extension (reported, not failing the test):
    [content] smoke fixture: content script ran and logged an error (×2)
    [background] [idpoly] GLOBAL ERROR: Error: smoke fixture: background threw at top level …
› 3 uncaught error(s) with no source the extension can be blamed for (the pages' own scripts, or Safari's message-less "Script error."); not counted.
✗ Test failed in Safari Technology Preview 27.0 (22627.1.8.19.1): 2 problem(s)
```

"Background started" means the background's shim answered, which it does before the extension's own code runs; a background whose code then throws still starts, and the throw is what fails the run.

### How it works

It is built on the `--debug` build ([ring buffer](#the-debug-build) and [RPC bridge](#the-debug-rpc-bridge)), so `--test` implies `--debug`. `wireSmokeTest` (`src/build/smoke.ts`) runs right after `transformManifest`, before viaduct wires content scripts of its own, and adds to the staged copy:

- a marker at the end of each of the extension's `content_scripts` entries (`__viaduct-smoke-<i>.js`) that records the entry index: in the isolated world in a global, for a `world: "MAIN"` entry as a `data-viaduct-smoke` attribute on `<html>`, the only thing the two worlds share;
- in front of each of the extension's isolated-world files, a marker naming the file about to run, so the `Script error.` Safari reports for that file's uncaught throw can be blamed on it ([[Safari Quirks]] E21);
- a probe entry on `<all_urls>` that carries the polyfill and the shim, so every page has an RPC endpoint even when none of the extension's entries match it, and "the probe didn't inject" tells a page that can't take content scripts from an entry that failed;
- the `storage` permission, without which Safari refuses the ring buffer's writes and a broken extension would come back with no errors recorded;
- a background when the extension declares none (an MV3 worker that goes through the usual worker-to-page conversion), and in front of a `background.scripts` list, which never gets the shim ([[Runtime Shim]]), a standalone agent built from the same `debug-ring.js` and `debug-rpc.js`.

The build gets bundle id `com.viaduct.test.<app>` unless `--bundle-id` is given, is team-signed (STP loads an ad-hoc build only after a manual *Allow Unsigned Extensions* each session, so no usable team exits `1` before building), and stays in the output directory. Then `runSmokeTest`:

1. refuses if STP is running (its extension settings live in memory and would overwrite ours, and it may be someone's session), checked before the build and again here;
2. registers the appex with `pluginkit -a` (no host app launch) and checks PlugInKit elected this copy, not another one with the same id;
3. enables it in STP's `WebExtensions/Extensions.plist` (through Foundation via `osascript -l JavaScript`; the file is a binary plist with dates) with every manifest permission and `*://*/*` granted, what a user would click through in Settings;
4. serves a harness page on `127.0.0.1` and launches STP on it with `open -g -j`, hidden and without focus. The page long-polls the CLI for RPC requests, posts them into its content script and sends the replies back, so nothing needs AppleScript. Until the probe answers it reloads the page every 8 s, in case STP loaded the page before the extension;
5. pings the background, then for each URL has the background open a background tab, waits for `status: "complete"` (30 s), and asks the tab's top frame which markers ran (`tabs.sendMessage` to `frameId: 0`, answered by the RPC listener the shim installs in every content script), waiting up to 6 s for `document_idle` entries;
6. waits 2 s for the ring to flush and reads it: the in-memory entries of the background, the harness page and each test page (read before its tab closes), plus the stored copy through the background (or from disk with the `--logs` reader when the background never answered). It keeps one of each entry written since the test began and sorts them;
7. closes its tabs, quits the STP it launched (quit Apple event, `SIGTERM` only to its own pid if that fails), removes its `Extensions.plist` entry, and unregisters the build (`pluginkit -r`, `lsregister -u`). The cleanup is synchronous and also runs from an exit handler, so Ctrl-C leaves nothing behind either. The extension's storage under STP's `WebExtensions/Default/` stays, so `viaduct --logs com.viaduct.test.<app>` can still read the full ring afterwards.

Safari itself is never quit, focused or reconfigured, but it isn't isolated either: PlugInKit registrations are system-wide, so a running Safari discovers the test build the moment step 2 registers it, and again when step 7 removes it. Safari 27.3 (22626.1.17) can crash on that when its Settings → Extensions pane is open. While inserting the new row, `-[ExtensionsPreferences tableView:viewForTableColumn:row:]` asks whether the extension is enabled, Safari decides to disable and block it (`-[WBSExtensionsController _disableAndBlockExtension:]`), and removing the row in the middle of the insert throws inside `NSTableRowData`, which aborts Safari (seen once in a Bitwarden `--test`, 2026-12-17). Close that pane before running `--test`.

Registration isn't the only leak. During one Bitwarden run, Safari's own `WebExtensions/Extensions.plist` gained an entry for `com.viaduct.test.BitwardenPasswordManager.Extension` with `Enabled: true`, the same `AddedDate` as STP's, and the year-4001 permission grants step 3 writes, although viaduct only ever writes STP's file. From then on every `--test` of that build also loaded it into regular Safari, where its spinning background held a WebContent process at 85% CPU until it was killed. How the state crossed over isn't known (extension sync between the two browsers is the likely path). If a regular Safari process spins after a `--test`, check Safari → Settings → Extensions for a `com.viaduct.test.*` entry and turn it off.

### What it can't tell you

- The message of a content script's uncaught error. Safari hides it ([[Safari Quirks]] E21); the run names the file and the page, and the page's Web Inspector shows the message.
- Errors in `world: "MAIN"` scripts: the ring buffer doesn't run in the page world. Whether they injected is still checked.
- Subframes: markers are read from the top frame only.
- Anything a page only does after user input, a popup or side panel, or a login. It is a boot check, not a functional test; drive the rest through the RPC bridge.
- Uncaught errors the content world hears from the page's own scripts are listed under `unattributedErrors` and never fail a run, together with the rerun guard's deliberate throws ([[Safari Quirks]] E4, E20), which Safari reports as the same bare `Script error.`.

---

## When each attempt costs someone a reinstall

The protocol above is about finding the cause. This one is about not spending another
person's afternoon doing it. Every live iteration costs a human a convert, an install, a
Safari relaunch, a permission grant and a console copy-paste, so a guess shipped to them
is far more expensive than the same guess tested locally.

These rules come from a Tampermonkey session that took roughly ten reinstall rounds to
land fixes that one local test would have caught. They are worth following even when the
next attempt feels obviously right.

**Write the end-to-end test before the first reinstall.** If a feature spans two halves,
a background that produces and a page that consumes, test both halves in one test:
publish from the real shim into a fake storage, then run the real generated injector
against it in a page sandbox and assert the payload actually executed. Build it from data
shapes captured live (a `getScripts()` dump, a real record from `chrome.storage.local`),
not from what the API docs say the shape should be. The Tampermonkey injector was fixed
four times against invented shapes before a test using the real ones settled it.

**Never write `catch {}` in the path being debugged.** A swallowed rejection is
indistinguishable from a code path that never ran, and the difference is exactly what is
being investigated. Two silent catches in the user-script wiring turned "the listener is
attached to a dead stub" into three rounds of guessing.

**Never gate a diagnostic on the condition under test.** A trace that only logs when the
registry is non-empty cannot tell an empty registry from a listener that never fired.
Log the entry to the path, then the decision, then the outcome.

**Make diagnostics visible from where the tester is standing.** A content script runs in
the isolated world, so asking someone to read `window.__yourFlag` from the page console
returns `undefined` whether it ran or not. Log to the console instead, prefixed, and say
which console to read. Safari's console also evaluates a multi-line paste as one program
and prints only the last value, so hand over one snippet that logs a labeled object
rather than several bare expressions.

**Confirm host access before believing any negative result.** Safari defaults broad host
access to Ask, and withholds content scripts *and* tab/navigation events for sites that
were never granted. **Every `--install` reinstalls the app and resets the grant.** A
"nothing happened" from a build whose access was not re-granted is not evidence of
anything, and a platform conclusion drawn from one is worse than no conclusion. See
[[Safari Quirks]].

**Verify the artifact before theorizing about behavior.** Before reasoning about why an
injected file misbehaves, confirm it is in `staged_extension/`, declared in the written
manifest, and present in the installed bundle. This costs one shell command and
invalidates whole branches of speculation.

**Do not build viaduct-internal channels on `runtime.sendMessage`.** It broadcasts to
every listener and the **first `sendResponse` wins**, so the converted extension's own
background handler can consume the message and answer with its own shape. Tampermonkey
did exactly that, on all twelve retries, and the reply came back as `undefined` rather
than an error, which is indistinguishable from nobody listening. Use `storage.local` for
anything the shim needs to hand to its own injected code: no race, and it survives the
background being torn down.

**A backfilled API is not distinguishable from a real one by truthiness.** The shim fills
missing namespaces with inert events so a module-eval read cannot throw, so
`chrome.webNavigation.onCommitted` is always present and `addListener` always succeeds.
Anything that depends on an event actually firing must check `__c2sInert` (see
`event()` in the shim). Reporting a signal as wired because the object exists produces a
log line that confidently lies.

**Label evidence quality when recording a finding.** "Safari delivers no navigation
events" written into a commit message from tests run without host access granted becomes
a fact the next person builds on. Say what was observed, under what conditions, and what
remains unverified. A wrong platform claim in the wiki is more expensive than a gap.

---

## Per-extension reports (local-only)

After a debug session, the outcome is captured as a per-extension report under **`reports/extension-tests/`**, following a **problem → process → solution → what's left** structure. **`reports/` is gitignored**: these are local QA notes, **not shipped** to the public repo.

They were introduced in commit **`7bd822d`** *"docs: add per-extension Safari test reports + live-testing debug protocol"*, which added reports for real extensions, `uBlock-Origin.md`, `Bitwarden.md`, `Grammarly.md`, and an index `README.md` (e.g. *"uBlock (working), Bitwarden (UI works; WASM SDK …)"*). They record which extensions convert cleanly, which have platform-limited pieces, and what remains open.

---

### See also

- [[Runtime Shim]], `safari-compat-shim.js`, the `__C2S_DEBUG__` gate, the ring-buffer logger, and the traced sections
- [[CLI Reference]], `--debug`, `--logs`, `--test`, `--uninstall`, `--install`, `--force`, `--clean`, `--doctor`
- [[Build and Install]], the reinstall cycle and verifying the shim reached the installed `.appex`
- [[Architecture]], the pipeline and the build-before-`dist/` rule
