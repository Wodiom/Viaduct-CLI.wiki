# Limitations and FAQ

An honest catalog of what conversion **cannot** fix. Almost everything on this page is a Safari / WebKit / Apple platform constraint, not a viaduct bug. viaduct's job is to document these clearly, stub what it can so the extension still loads, and point you at the real remediation, so you don't file a bug for something no shim can change.

If something here bites you, please **don't** open a conversion bug. Read the remediation, and if you still think it's wrong, use the [issue taxonomy](#issue-taxonomy-which-template-to-file) at the bottom to pick the right template.

---

## Contents

- [Limitations, what conversion can't fix](#limitations-what-conversion-cant-fix)
  - [Blocking `webRequest` can't block in Safari](#1-blocking-webrequest-cant-block-in-safari)
  - [`chrome.identity` / hardcoded OAuth redirect can't complete login](#2-chromeidentity--hardcoded-oauth-redirect-cant-complete-login)
  - [A site's `frame-ancestors` allowlist cannot name a Safari extension](#2b-a-sites-frame-ancestors-allowlist-cannot-name-a-safari-extension)
  - [`storage.sync` doesn't sync across devices (unless `--icloud-sync`)](#3-storagesync-doesnt-sync-across-devices)
  - [Native messaging has no host manifest / host binary](#4-native-messaging-has-no-host-manifest--host-binary)
  - [`declarativeNetRequest` header rules do nothing on web pages](#5-declarativenetrequest-header-rules-do-nothing-on-web-pages)
  - [APIs with no Safari equivalent are stubbed](#6-apis-with-no-safari-equivalent-are-stubbed)
  - [Platform-internal issues that are NOT converter bugs](#7-platform-internal-issues-that-are-not-converter-bugs)
  - [Code evaluated in a `sandbox` page can't run](#8-code-evaluated-in-a-sandbox-page-cant-run)
  - [`runtime.id` is a bundle id, not a URL host](#9-runtimeid-is-a-bundle-id-not-a-url-host)
  - [No bookmarks API](#10-no-bookmarks-api)
  - [Files conversion skips or refuses](#11-files-conversion-skips-or-refuses)
- [Requirements](#requirements)
- [FAQ](#faq)
- [Issue taxonomy, which template to file](#issue-taxonomy-which-template-to-file)

---

## Limitations, what conversion can't fix

Each entry below follows the same shape: **What breaks**, **Why** (the platform reason), **Real fix**.

### 1. Blocking `webRequest` can't block in Safari

**What breaks.** Ad/content blockers built on the blocking form of `webRequest`, full **uBlock Origin**, AdGuard's blocking engine, and similar, do not block network requests in Safari. The extension still installs, and its **cosmetic / element-hiding** features (CSS injection that hides ad slots) still run. viaduct reports this class of extension with an `error`. An MV2 password manager or proxy VPN that asks for `webRequestBlocking` only to answer `onAuthRequired` isn't in this class and converts; the error needs a blocking listener on `onBeforeRequest`, `onBeforeSendHeaders` or `onHeadersReceived` (`b9d03fd`, see [[Analyzer]]).

**Why.** WebKit decides whether to allow, redirect, or cancel each request **before** any extension JavaScript runs, and it ignores the blocking return value your listener produces. The decision happens *below* the JS layer, so there is nothing for a shim to intercept, no polyfill can change an outcome that is already decided by the time your code executes.

**Real fix.** Convert the extension's **`declarativeNetRequest` build** instead. Safari honors DNR rulesets, so a DNR-based blocker blocks for real once converted. For uBlock Origin specifically, that means **uBlock Origin Lite (uBOL)**, which ships as a pure-DNR extension. Convert uBOL, not full uBO. *(`dbe3442` added the analyzer flag for this class; `644e97e` documents the uBO → uBOL guidance.)*

### 2. `chrome.identity` / hardcoded OAuth redirect can't complete login

**What breaks.** Extensions that authenticate with `chrome.identity` (`launchWebAuthFlow` / `getAuthToken`) or a **hardcoded `chrome-extension://` OAuth redirect URI** cannot complete login after conversion. The shim stubs the call so it rejects cleanly instead of throwing, but the sign-in still fails.

**Why.** The OAuth client is registered **on the identity provider's server** against the *original* Chrome extension's identity and `chrome-extension://` scheme. Safari can't reproduce that origin, every install gets its own per-install origin, so the redirect the provider expects never matches. This is registered state on someone else's server, not anything in your bundle.

**Real fix.** The **provider** has to register a Safari-compatible redirect or a **hosted HTTPS callback** flow. This cannot be fixed by conversion alone. See **[[OAuth Bridge]]** for the redirect patterns viaduct supports and how to wire a hosted callback.

### 2b. A site's `frame-ancestors` allowlist cannot name a Safari extension

**What breaks.** An extension page that embeds a first-party site in an iframe comes up blank, with `Refused to load https://… because it does not appear in the frame-ancestors directive of the Content Security Policy` in that page's console. Anything the extension does inside the frame is unreachable, including whatever UI lives there.

**Why.** The site decides who may embed it, and the list is written for Chrome. claude.ai serves this on the panel URL its extension embeds:

```
frame-ancestors 'self' chrome-extension://fcoeoabgfenejglbffodgkkbkcdhcgfn
                       chrome-extension://dngcpimnedloihjnnfngkgjoidhnaolf
```

A converted extension page is `safari-web-extension://<per-install UUID>`, which is not on that list and cannot be added to it: the UUID differs per install, and the header comes from the site's server. Nothing in the bundle influences the check.

Stripping the header is not available either: Safari's `declarativeNetRequest` accepts a header rule and then never applies it (see limitation 5). The native-host retry covers blocked API requests, not a frame navigation the browser refuses before any request leaves.

**Real fix.** The site adds a source the Safari origin can match, `frame-ancestors safari-web-extension:` being the practical one, since per-install UUIDs make an exact origin impossible. Until then, look for a non-embedded mode: the embed is often a newer opt-in path with the older native UI still shipping beside it. Claude for Chrome was that shape until 1.0.102. Up to 1.0.91 its options page carried a *"New side panel experience"* toggle whose off position restored the classic panel; 1.0.94 dropped the toggle and serves the choice from its feature-flag endpoint, but still renders the classic panel when its page is opened with `?mode=window`, the URL its own scheduled tasks use. viaduct derives that query from the bundle at conversion (the `windows.create` form of the panel page) and opens the popover with it, so a plain conversion gets the classic panel, which signs in and runs; `--panel-query` overrides it ([[CLI Reference]]). For that extension the frame-ancestors list is not even the first blocker: the panel's cookie probe (`claude.ai/api/bootstrap` from the extension origin) comes back anonymous in Safari, and the framed page itself only talks to a host whose origin matches a Chrome id. [[Safari Quirks]] E11 carries the measurements. 1.0.102 closed the classic panel, and the extension no longer works in Safari ([[Tested Extensions]]).

### 3. `storage.sync` doesn't sync across devices

**What breaks.** By default, `chrome.storage.sync` reads and writes keep working and data **persists**, but it does not sync across a user's devices.

**Why.** Safari gives web extensions no iCloud-backed sync: its own `storage.sync` is a local-only area (and the shim maps `storage.sync` onto `storage.local` where a host has none). Replicating needs a native piece with an iCloud entitlement, which only a team-signed app can carry.

**Real fix.** Convert with **`--icloud-sync`** and a paid Apple Developer Program team (`--team <id|auto>` or `--install`). `storage.sync` then replicates through iCloud key-value storage across the Macs, iPhones and iPads signed in to the same Apple Account that have the app installed. What to expect:

- **Not instant.** The extension's appex is a short-lived process, so iCloud can't push a change into the extension. The background page pulls when it starts, shortly after a write, and every minute while it runs; a change from another device shows up then (plus however long iCloud takes to deliver it, usually seconds, longer under Apple's throttling).
- **Conflicts:** when this device and iCloud both changed the same key since they last agreed, iCloud's value wins, as Chrome's own first sync does, so a fresh install's defaults never overwrite the settings you already have elsewhere.
- **Free personal teams can't use iCloud**, so the flag refuses them; an ad-hoc, unsigned or `--temp-load` build can't carry the entitlement either.
- **Not migrated:** values a build without the flag stored in `storage.sync` stay in Safari's local area and aren't copied over.
- **Only `.storage.sync` member accesses are rerouted** (rewritten to the shim's `storage.__viaductSync` at conversion, since Safari's own `storage.sync` slot can't be replaced from JS). A bundle that destructures `const { sync } = chrome.storage` or reads `storage["sync"]` keeps Safari's local-only area.
- Chrome's quotas apply (`QUOTA_BYTES` 102400, `QUOTA_BYTES_PER_ITEM` 8192, `MAX_ITEMS` 512) with Chrome's error messages; the per-minute and per-hour write limits are not enforced.

Without the flag nothing changes. If cross-device state must also reach browsers other than Safari, back it with your own hosted sync service.

### 4. Native messaging has no host manifest / host binary

**What breaks.** `chrome.runtime.connectNative` / `sendNativeMessage` have no Chrome-style **host manifest** and no separate **host binary** in Safari. The analyzer flags any use.

**Why.** Safari routes native messages to the **containing macOS app**, not to a standalone host process registered by a JSON manifest. There is no equivalent of Chrome's native-messaging host registration.

**Real fix.** viaduct ships a **native-messaging broker**: the container app runs a loopback broker that launches the Chrome native-messaging host from its on-disk manifest and pipes the stdio framing, and the sandboxed app extension relays to it. The extension's `runtime.connectNative` / `runtime.sendNativeMessage(host, …)` calls go there, so an installed Chrome host keeps answering. The calls are rerouted at conversion, so one made through a variable holding `runtime` (`const r = chrome.runtime; r.connectNative(…)`) isn't seen and reaches Safari's own slot instead of the broker (`e29b25d`). The permission stays; the host model changes. *(Broker added in `05cc244`; usage flagging in `a9c2e80`.)*

To answer in Swift instead, write the code in **`ViaductNativeHooks.swift`**, next to `SafariWebExtensionHandler.swift` in the generated project. The generated handler hands it every message that isn't viaduct's own, and messages reach it through Safari's own slot, `browser.runtime["sendNativeMessage"]("application.id", message)`, from the background or an extension page. Don't edit `SafariWebExtensionHandler.swift` itself (earlier versions of this page said to): viaduct regenerates it on every run. Re-running viaduct into the same output dir keeps the hooks file and any files you add to the project, in their targets, and saves edits to generated files under `viaduct-backups/`. Details under *Your own native code* in **[[Build and Install]]**.

### 5. `declarativeNetRequest` header rules do nothing on web pages

**What breaks.** Every `modifyHeaders` rule that targets **web pages**, in both **static rulesets** and **dynamic** `updateSessionRules` / `updateDynamicRules` calls: navigations, a page's subresources, rules scoped to a page's domain or tab, and every response-header rule. Spoofing `User-Agent` or `Referer` for a site, stripping `Cookie`, a **CORS bypass**, removing `X-Frame-Options` — none of it converts. Every other rule in the ruleset is kept and works.

**What still works.** Header rules aimed at the extension's **own** `fetch`/XHR requests, static or dynamic: the shim applies them itself (an auth or client header on the extension's API calls, for example). Settable headers go out with the request; forbidden ones such as `User-Agent` only reach the server when the request is retried through the native-host proxy. The conversion note says how many dropped rules fall on each side ([[Safari Quirks]] D1a).

**Why.** Safari *accepts* such a rule, stores it and lists it back, and then never applies it to a request. Measured on Safari 26.6.2 against a live server, with a `block` rule in the same call blocking correctly as the control — so the rule list is compiled and live and the header action alone is inert. Response headers are not implemented at all (WebKit bug 263818), and a header name off WebKit's 93-name allowlist makes the call throw *synchronously*, which would abort the extension's own registration code. Full evidence table in [[Safari Quirks]] D1.

**Real fix.** For web pages, none in the browser: page requests never pass through extension code, JS cannot set forbidden headers, blocking `webRequest` cannot rewrite them, and DNR ignores them. A header the extension needs on its own backend calls can be set by a **native-messaging proxy**, which fetches server-side and can set anything; that is what the shim's proxy retry does.

**Two related DNR warnings** (rules are *dropped*, not crashed):

- **`regexFilter`**: Safari supports only a **limited regex subset** and silently drops any rule it can't compile. viaduct warns when a ruleset uses `regexFilter` so you know coverage may be incomplete.
- **Rule-count overflow**: enabled static rules over the count Safari honors (~the documented static-rule guideline, ~30,000) are **ignored** by Safari; viaduct warns.

### 6. APIs with no Safari equivalent are stubbed

**What breaks.** Chrome APIs that Safari simply doesn't implement (e.g. `chrome.declarativeContent`, and others in the compat table) are **stubbed** so the extension loads and doesn't throw, but the **underlying feature doesn't work**. For example, `declarativeContent` rules never fire (the shim stubs the rule constructors so registration succeeds silently).

**Why.** A stub is the least-bad option: without it, the missing API throws on first access and can take the whole extension down at load. Stubbing keeps the extension alive; it can't conjure a capability WebKit doesn't have.

**Real fix.** The **analyzer reports each stubbed API with a suggested remediation**: read that output; it's per-API. See **[[Runtime Shim]]** for what each stub does and **[[Analyzer]]** for how to read the report.

### 7. Platform-internal issues that are NOT converter bugs

Some failures you'll see in Safari originate **inside WebKit / the OS**, downstream of anything viaduct touched. They surface during real-world debugging of converted extensions, and chasing them in the converter is wasted effort, the extension's bundle is correct; the platform is imposing its own rules. Document them, don't file conversion bugs:

- **WebAuthn / passkey RPID mismatches.** The relying-party ID the site asserts doesn't match the origin Safari presents for the extension context, so a passkey ceremony fails. This is origin/RPID policy enforced by WebKit + the authenticator, not a manifest or shim defect.
- **WASM-SDK / dynamic chunk loaders.** viaduct already handles the common cases, webpack's async chunks are **pre-registered in `background.html`** so chunk loading keeps working, and `wasm-unsafe-eval` is preserved (Safari supports WebAssembly compilation and, unlike `'unsafe-eval'`, `'wasm-unsafe-eval'` does **not** enable `eval()`). SDKs that fetch or compile WASM in ways WebKit refuses are a WebKit limitation, not a conversion failure.
- **Webfont CSP refusals.** Safari refusing to load a webfont because of a strict/mismatched `font-src` is a **CSP decision by the browser**, independent of conversion.

If you hit one of these, treat it as a **platform report** (or a site/SDK issue), not a viaduct conversion bug.

---

### 8. Code evaluated in a `sandbox` page can't run

Safari doesn't sandbox the pages in `sandbox.pages`, and evaluating a string there is refused even though the page's own CSP allows it. An extension that downloads code and runs it there (Zotero Connector's site translators) loads and then can't do its job. See [[Safari Quirks]] A11.

### 9. `runtime.id` is a bundle id, not a URL host

Safari's `runtime.id` is the app extension's bundle id, for example `com.viaduct.Foo.Extension (TEAMID)`. viaduct rewrites the common ways bundles compare it against URLs, but code that drops it into a CSS selector or an HTML attribute unquoted gets an invalid selector. Hypothesis does that in its boot script, and its sidebar never starts.

### 10. No bookmarks API

Safari has no `chrome.bookmarks`. The shim keeps an in-memory tree so the API answers, but it isn't Safari's bookmarks, so a bookmark sync extension like Floccus has nothing real to sync.

### 11. Files conversion skips or refuses

Conversion reads the bundle as text and doesn't follow it outside the extension:

- **A computed path to an excluded file.** Staging drops dev files by name (`node_modules/`, `*.md`, `package.json`, …) and keeps one when the manifest or the extension's own HTML, JS or CSS names it literally. A file the code loads through a path it builds at runtime is still dropped (`6b3b65e`, see [[Input Handling]]).
- **Paths outside the extension.** A `service_worker`, `importScripts` target, `default_popup` or icon path that climbs out of the extension (`../`) is ignored with a warning, never read or rewritten (`ea130ee`, `343a491`).
- **Archives over 2 GB.** A zip or CRX that would expand past 2 GB is refused before it is unpacked, as a likely decompression bomb (`fc5cf65`). The largest real extension tested expands to about 130 MB.

## Requirements

Recapping what you need to run viaduct at all:

- **macOS with a full Xcode install**: *not* just the Command Line Tools. The packaging and build steps call `xcrun safari-web-extension-packager` and `xcodebuild`, which ship with Xcode. (This is also why viaduct is **macOS-only**: there is no Xcode on Windows or Linux.)
- **Node.js 18.11 or newer** (`4cee6e2`).
- For `--platforms ios --install`: Xcode 15 or newer (it ships `devicectl`), an Apple ID signed in to Xcode → Settings → Accounts, and an iPhone or iPad paired with the Mac, with Developer Mode on and unlocked when the run starts.
- **No runtime dependencies.** TypeScript and `@types/node` are the only dev dependencies.

Verify your toolchain any time:

```
viaduct --doctor
```

`--doctor` checks that Xcode (not just CLT), the packager, and `xcodebuild` are present and reports what's missing. See **[[CLI Reference]]** for its full output.

---

## FAQ

### The extension installed but disappears when I restart Safari.

Expected for **ad-hoc (unsigned) builds**. Without `--team`, Safari only loads the extension while **"Allow Unsigned Extensions"** (Develop menu) is on, and that toggle **resets every time Safari restarts**. With `--install`, viaduct sets the toggle and bounces Safari for you (pass `--no-safari-restart` to skip the bounce).

For persistence across restarts, **team-sign it**: `--team` (or `--team auto`, or plain `--install`, which auto-detects your Team ID from Xcode or your signing certificate). A team-signed build loads without the unsigned toggle and survives quitting Safari. See **[[Build and Install]]**.

### My toolbar button does nothing in Safari.

Safari **does not dispatch `action.onClicked`** on the toolbar button. viaduct wires a workaround at convert time: if your background registers `action.onClicked`, it installs a **synthetic popup** that replays the click to your listeners on open (a brief popover), or an **in-page hotkey** path that avoids the popover entirely.

The catch: both paths read the click handler at convert time. viaduct looks for an `onClicked.addListener` on the action (`action`, `browserAction`, `pageAction`, or an alias of one) in the background files; a handler registered some other way isn't seen. The hotkey also needs the message the handler sends to the tab to be a literal all the way down, such as `{type: "TOGGLE"}`; a message built from variables falls back to the popup bridge (`217437a`). An action that has a `default_popup` gets neither, and keeps its popup and its `_execute_action` shortcut, because Chrome never fires `onClicked` for it either (`7f059f6`). See **[[Safari Quirks]]** A5.

### The popup / sidebar toggles but never appears.

Usually one of two dynamic-URL problems:

1. **`use_dynamic_url: true` on `web_accessible_resources`.** This is Chrome-only; in Safari the resource fails to serve and `chrome.runtime.getURL()` hands back an **unservable URL**, so the panel 404s silently. viaduct **clears it** (sets `use_dynamic_url: false`) so the resource loads at its static extension URL. If you're on an older conversion, re-convert.
2. The general **dynamic-URL 404 class**: a page requested at a rotated/dynamic URL that Safari never registered. Point the UI at the static extension URL.

### Can I use this on Windows or Linux?

**No, macOS only.** Conversion depends on Xcode (`safari-web-extension-packager`, `xcodebuild`), which only exists on macOS. There is no Windows or Linux path.

### Do I need to publish to the App Store?

**No, not for development.** For local dev / temp-load, no signing account is needed. For a build that **persists across Safari restarts**, use **team signing** (`--team`). The **App Store is only for distribution** to other users, not required to run your own converted extension.

When you do want to ship it, viaduct builds what Xcode's Organizer would, with a paid Apple Developer Program team:

- `--export app-store` or `--export testflight` (internal testers only) exports for App Store Connect, and `--upload` sends it there with the Apple account signed in to Xcode. Create the app in App Store Connect with the same bundle id first. The version is the manifest's, and the build number defaults to the current time, so every upload gets a higher one; `--build-number` sets it yourself.
- `--export developer-id` makes a Mac app you can hand out yourself, once you notarize it (`xcrun notarytool`, then `xcrun stapler staple`).
- `--archive` alone leaves the `.xcarchive` for Xcode → Window → Organizer.

The distribution exports need an Apple Distribution or Developer ID certificate, which only the team's Account Holder or an Admin can create. An extension that uses native messaging can't go to the Mac App Store: its container app has to run unsandboxed to launch the native host, and the run warns about it. Screenshots, description, privacy answers and export compliance are still done in App Store Connect. See [[Build and Install]] → Distribution.

### How do I edit an extension's keyboard shortcuts?

In **Safari → Settings → Extensions**. Safari has **no `chrome://extensions/shortcuts` page**. Note also that Safari honors at most **4** command shortcuts with a suggested key; if your extension declares more, viaduct keeps the first four's default chords and strips the rest's, those commands still exist and stay **bindable by the user in Safari → Settings → Extensions**, they just ship without a default shortcut. Shortcuts also require a **Ctrl/Command/Alt modifier** or Safari ignores them.

### How do I convert a real ad blocker?

Use the **DNR-based** build, not the blocking-`webRequest` one. For uBlock Origin that means **uBlock Origin Lite (uBOL)**. Full uBO's blocking can't work in Safari (see [Limitation #1](#1-blocking-webrequest-cant-block-in-safari)); uBOL blocks for real because Safari honors DNR rulesets.

### What's the fastest way to iterate?

**`--temp-load --watch`** on the unpacked folder. `--temp-load` stages the extension for Safari 18+'s **"Add Temporary Extension…"** (Settings → Developer), **no Xcode build, no signing**; `--watch` restages it on every save, new files and manifest edits included:

```
viaduct ./my-extension --temp-load --watch
```

Add the staged folder once in Safari (Settings → Developer → enable "Allow Unsigned Extensions", then click "Add Temporary Extension…" on the same tab, `d7e94ab`), then after each save click **Reload** on it in Settings → Extensions. A temporary extension is gone after a Safari quit, so add it again then. When you need the real app (native messaging, a proxy host, anything that persists), `--watch` with a build rebuilds and, with `--install`, reinstalls on every save; Safari reloads the extension when the app is replaced. See **[[Testing and Debugging]]**.

### Free vs. paid Apple account, what's the difference for persistence?

A **free personal Apple team** works, but its provisioning profile **expires about every 7 days**: just re-run the command to re-sign. A **paid Apple Developer Program** account lasts **about a year**. Auto-detection picks a team Xcode holds an account for (`IDEProvisioningTeamByIdentifier` / `IDEProvisioningTeams`, in both the `com.apple.dt.Xcode` and `com.apple.dt.xcodebuild` domains) or one with a codesigning identity in your keychain. The provisioning profiles on disk only choose among those, newest first; a profile never nominates a team on its own, because profiles outlive the account that installed them. Only when neither source has a team does the build drop to ad-hoc signing.

### I signed in to Xcode but viaduct still says "No Apple team found".

Xcode caches the team id only after it has provisioned something, and it does not create a development certificate until the first signed build, so a freshly added account can leave every on-disk source empty. Open Xcode → Settings → Accounts, select the account, **Manage Certificates → + → Apple Development**; that writes both the certificate and the cached team, and the next run detects it. Or skip detection entirely and pass the id: `--team <TEAMID>`, from developer.apple.com → Account → Membership details.

Until a team is found the run still completes — it warns, falls back to ad-hoc, and exits `0`. Only a team that reached `xcodebuild` and came out ad-hoc anyway is a failure.

### Can I install the converted extension on my iPhone or iPad?

Yes, for your own devices: `viaduct <input> --platforms ios --install` builds the iOS app, signs it with your Apple team, and installs it on the paired device that is connected and unlocked (pass `--device <name|UDID>` when several are). Then turn it on in Settings → Apps → Safari → Extensions on the device. It has to be team-signed, so with no Apple account in Xcode the run stops before building. A free personal team's profile lasts about 7 days, after which the app stops opening until you re-run the command. `--ipa <file.ipa>` writes the app to a file instead, and `--unsigned` makes one you sign yourself; no device installs an unsigned `.ipa` as it is. Giving the extension to other people still goes through the App Store or TestFlight. See [[Build and Install]].

### The iOS install says no device is connected, but my iPhone is right here.

The run only picks a device that is paired, reachable and unlocked, and the `✗` line lists every paired device with what is wrong with it. `not reachable` means devicectl can't see it right now: plug it in by USB, or wake it and keep it on the Mac's Wi-Fi network. `locked` means unlock it; devicectl can't install on a locked device. A phone that is only on Wi-Fi can also drop out of reach once its screen turns off. `viaduct --doctor` shows the same list without running a conversion.

### Every reinstall signs me out of the extension.

Something on your Mac is removing the old app from macOS's app registry while viaduct replaces it. Safari then treats the reinstall as an uninstall followed by a fresh install and deletes the extension's saved data, sign-in included. Seen live with **Replacicon** (the icon-customizing app): when an app bundle is replaced, Replacicon fails to resolve its saved link to the old copy and unregisters the app. The system log shows the sequence: `log show --last 10m --predicate 'process CONTAINS "Replacicon" OR (process == "lsd" AND eventMessage CONTAINS "will unregister")'`, then `nehelper … Received an apps uninstalled notification with bundle IDs (com.viaduct.<Name>)`. Quit the tool while you install. After such a wipe the extension runs its first-install behavior once, as Chrome would on a fresh install; if a later reload strands the page bridge in the sign-in tab it opened, viaduct reloads that tab ([[Safari Quirks]] E17).

---

## Issue taxonomy, which template to file

The three issue templates on [Viaduct-CLI](https://github.com/Wodiom/Viaduct-CLI/issues/new/choose), where viaduct bugs are filed, encode a real failure taxonomy. **Pick the one that matches your symptom**: filing under the wrong one slows triage, and many "bugs" are the platform limits above.

| Your situation | Template | What to include |
|---|---|---|
| **The extension failed to convert**: viaduct exited with an error and produced no working output. | **Conversion Failure** (`conversion-failure`) | The **Chrome extension** (`.zip` or Chrome Web Store URL), the **full terminal error output** (paste it all), and your **OS & Xcode version** (e.g. macOS 15.2, Xcode 16.2). |
| **It converted fine but misbehaves in Safari**: no conversion error, wrong runtime behavior. | **Converted but broken** (`bug`) | **Extension** name/version, **expected** vs **actual** behavior (with **Safari console errors**), exact **steps to reproduce** (convert command → load → …), and **Safari & macOS version**. |
| **You want a capability viaduct doesn't have yet.** | **Feature request** (`enhancement`) | The **problem/motivation** (what you can't do today), a **proposed solution**, and any **alternatives / workarounds** you tried. |

**Before filing anything**, check this page: if your symptom is a documented limitation (blocking `webRequest`, `chrome.identity` OAuth, `storage.sync` not syncing, DNR header rules being inert on web pages, a stubbed API, or a WebKit-internal issue), it is **working as designed** and a bug report won't change the platform. The right move there is the listed remediation, or a **Feature request** if you have a concrete idea for a bridge viaduct could add.

---

**See also:** [[OAuth Bridge]] · [[Build and Install]] · [[Safari Quirks]] · [[Manifest Transform]] · [[Runtime Shim]] · [[Analyzer]] · [[CLI Reference]] · [[Testing and Debugging]]
