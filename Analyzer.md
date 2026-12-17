# Analyzer

The **analyzer** is viaduct's compatibility engine. Before (or instead of) converting a Chrome extension, it scans the manifest and every JS/CSS/HTML file for things Safari does differently, and produces a list of typed **issues**: an error/warning/info verdict, a human report (`CONVERSION_REPORT.md`), and a machine-readable JSON payload. It runs automatically inside every conversion and standalone via `--analyze`.

It lives in two functions:

| Function | File | Scope |
|---|---|---|
| `analyzeManifest(m)` | `src/manifest/manifest.ts` | The parsed `manifest.json`, permissions, CSP, version, commands, content-script config. Returns `{ issues, permissionsToRemove }`. |
| `scanExtension(extPath, manifest, platforms)` | `src/analyze/analyze.ts` | The files on disk, walks the package once and greps source for unsupported `chrome.*` calls, hardcoded URLs, icons, `_locales`, etc. Returns `Issue[]`. |

`--analyze` (in `cli.ts` → `analyzeOnly`) runs both and concatenates: `[...mIssues, ...scanExtension(...)]`.

See **[[Manifest Transform]]** for the boundary: the analyzer only *reports*; `transformManifest` is what actually rewrites the manifest. `--analyze` previews those rewrites (via `summarizeManifestChanges`) without writing anything.

---

## The issue model

Every finding is an `Issue` (`src/types.ts`):

```ts
type Severity = "error" | "warning" | "info";

interface Issue {
  severity: Severity;
  category: string;   // "api" | "manifest" | "permission" | "icons" | "i18n" | "ui" | "background" | ...
  message: string;    // what's wrong, in author-facing terms
  file?: string;      // "manifest.json" or a source path relative to the extension root
  line?: number;      // 1-based, for source hits
  fix?: string;       // the remediation shown after the message
  autoFixed?: boolean; // the converter handles this itself → non-blocking
  shimmed?: boolean;   // Safari rejects it, but the runtime shim emulates it → still works
  extensionWide?: boolean; // reported once per extension; `file` is just where the scan met it first
}
```

### Severity and the blocking gate

The three levels are not just cosmetic, **`error` blocks conversion.** The gate is a single function used everywhere so the terminal verdict, the Markdown report, and the process exit code can never disagree (`src/analyze/report.ts`):

```ts
export function countBlocking(issues, strict = false): number {
  return issues.filter(
    (i) => !i.autoFixed && (i.severity === "error" || (strict && i.severity === "warning"))
  ).length;
}
```

| Level | Meaning | Blocks conversion? |
|---|---|---|
| `error` | Safari (or the App Store, or the Xcode build) will reject the extension outright. | **Yes**: conversion aborts unless `--force`. An `autoFixed` error does not block. |
| `warning` | A feature degrades or misbehaves, but the extension still installs and loads. | No (unless `--strict`, which promotes warnings to blocking for CI). |
| `info` | FYI, or something the converter already handled. | No. |

Because `error` aborts the whole run, mis-classifying a "degrades but still works" case as `error` doesn't just flag one feature, **it kills the entire extension**. This is the single most important design constraint in the analyzer, and it's why blocking `webRequest` is a `warning`, not an `error`:

> Blocking `webRequest` can't block in Safari, but the listener still registers and fires as an observer, and every *other* feature of the extension keeps working. Flagging it as `error` aborted conversion for essentially every ad-blocker, password manager, and VPN. Downgrading to `warning` lets the extension install; the network-blocking feature degrades and DNR migration is the real fix. *(`aa89a20`)*

### `[auto-fixed]` and `[shimmed]`, the tags users see

Two booleans give the author reassurance instead of alarm, and surface as badges in the report:

- **`[auto-fixed]`**: the manifest rewrite handles it. The finding exists so you *know* it happened (e.g. an MV2 persistent background set to `persistent: false`, a dropped `key`/`update_url`, a version clamped to Apple's limits). `autoFixed` also removes the issue from the blocking count.
- **`[shimmed]`**: Safari rejects the API/permission, but the **[[Runtime Shim]]** emulates it, so the call won't throw. Shown as `_(shimmed, handled at runtime)_` in Markdown. *(`30509f8`)*

The two counts are **disjoint**: a shimmed issue is never also counted as auto-fixed, and the `[shimmed]` badge wins when both could apply:

```ts
if (i.shimmed) shimmed++;
else if (i.autoFixed) autoFixed++;
```

Both `printIssues` and the JSON payload carry separate `autoFixed` / `shimmed` totals.

---

## What gets checked

The analyzer's checks fall into manifest-level (`analyzeManifest`) and source-level (`scanExtension` / `scanJsContent`). The source scan reads each file exactly once; several "one note is enough" checks (favicon, hardcoded `chrome-extension://`, `chrome://settings`) fire at most once per extension.

### Master table

| Check (real function) | Sev | Safari reason | Remediation | Commit |
|---|---|---|---|---|
| **Unsupported `chrome.*` API** (`scanJsContent`, from `UNSUPPORTED_APIS`) | per-API (`error`/`warning`/`info`) | API absent or behaves differently in Safari WebKit. | Per-API `fix` from compat-data; some are `shimmed`. | `24424b4`, `744822b` |
| **Hardcoded `chrome-extension://<id>/` URL** (`HARDCODED_EXT_URL_RE`, JS/CSS/HTML) | `warning` | Safari assigns a random per-install origin; a baked-in 32-char id never resolves (resource 404s). | Build URLs with `chrome.runtime.getURL(path)`. | `24424b4` |
| **Non-PNG declared icon** (`scanExtension` icon loop) | `warning` | Safari's toolbar/store pipeline only renders PNG; `.svg`/`.webp`/`.jpg` shows a blank glyph and the App Store rejects it. | Convert to PNG, update the manifest path. | `24424b4` |
| **Missing declared icon** (icon loop) | `error` | File referenced in `icons`/`default_icon` isn't in the package → Safari fails to load the extension. | Add the file or remove the reference. | `0d9e8e4` |
| **Missing manifest-referenced file** (content scripts, background, popup, options, devtools, sandbox) | `error` | Safari silently drops the missing script/page. | Add the file or remove the reference. | `0d9e8e4` |
| **`content_scripts[].world:"MAIN"`** (`analyzeManifest`) | `warning` | Supported only on Safari 18.4+; on older versions the script silently doesn't run and never has `chrome.*` access. | Provide an ISOLATED-world fallback or feature-detect. | `0d9e8e4` |
| **Missing App Store description** (`analyzeManifest`) | `info` | The App Store requires a description for submission; Safari shows it in Settings → Extensions. | Add a short `description`. | `24424b4` |
| **Keyboard shortcut: no primary modifier** (`analyzeCommands`) | `warning` | A chord with no `Ctrl`/`Command`/`Alt` (Shift-only counts as none) is silently dropped, the command gets no shortcut. | Use e.g. `Command+Shift+Y`. | `24424b4` |
| **Keyboard shortcut: ChromeOS-only modifier (`Search`)** (`analyzeCommands`) | `warning` | Safari recognizes `Ctrl`/`Command`/`Alt`/`Option`/`MacCtrl`/`Shift` only; ChromeOS's `Search` has no equivalent. | Use a Safari-supported modifier. | `24424b4` |
| **>4 commands with a shortcut** (`analyzeCommands`) | `warning` `[auto-fixed]` | Safari rejects the whole manifest on a 5th `suggested_key`; the transform strips the default chord from the extras. | Extras still bindable in Safari → Settings → Extensions. | `0d9e8e4` |
| **`_locales` present, no `default_locale`** (`scanExtension`) | `error` | Chrome *and* Safari reject the load. | Add `default_locale`. | `744822b` |
| **`default_locale` has no / invalid `messages.json`** (`scanExtension`) | `error` | Opaque load failure. | Create/fix the default locale's `messages.json`. | `744822b` |
| **Non-string `default_locale`** (`scanExtension`) | `error` | It has to name a `_locales` subfolder; a number or object can't. | Set it to a locale name such as `"en"`. | `c1f1410` |
| **Unresolvable `__MSG_*__` in `name`/`description`** (`scanExtension`, strict resolver) | `error` | Chrome localizes manifest fields from `default_locale` **only**, and substitutes a token anywhere in the string (`"__MSG_appName__ Beta"`), not only a whole-string placeholder. An unresolved token renders literally in the name, and the App Store rejects a placeholder name. Any `__MSG_` token in the field is checked; the fix names only the keys that don't resolve. | Add the key to the default locale, or use a plain string. | `744822b`, `11808c5` |
| **URL match pattern left in `permissions` (MV3)** (`analyzeManifest`) | `warning` | Legal MV2, but under MV3 a host pattern in `permissions` is silently ignored, grants no host access. | Move it to `host_permissions`. | `0d9e8e4`, `1156251` |
| **Invalid content-script `matches` pattern** (`analyzeManifest`) | `error` | Safari drops the *entire* content script for one bad pattern. | Correct or remove the pattern. | `24424b4` |
| **Invalid `host_permissions` pattern** (`analyzeManifest`) | `warning` `[auto-fixed]` | Chrome-only schemes (`ws://`/`wss://`) can't be granted; Safari gives no host access. Transform drops the bad entry; the rest still apply. | (handled) | `0d9e8e4` |
| **Missing / non-numeric / out-of-range `version`** (`analyzeManifest`) | `warning` / `info` (`[auto-fixed]` when truncated/clamped) | Apple's `CFBundleShortVersionString` needs ≤3 dot-separated integers each ≤65535; a suffix like `-rc1` fails the Xcode build. Missing version fails the build. | Use a numeric dotted version (`1.2.3`). | `24424b4` |
| **Non-string `version`** (`analyzeManifest`) | `error` | Chrome and Safari reject a manifest whose `version` is a number, array, object or boolean ("version must be a string, got …"), and there's no safe guess at the intended string (`1.10` as a number is `1.1`). Under `--force` the value passes through unchanged. | Quote the version, e.g. `"1.0.0"`. | `4a7a8f8` |
| **Native messaging, `connectNative`/`sendNativeMessage`** (source, from `UNSUPPORTED_APIS`) | `info` `[shimmed]` | No native-messaging-hosts manifest in Safari; the container app runs a loopback broker that launches the Chrome host and relays stdio. The extension starts the container app when it needs it ([[Build and Install]]). | Install the companion host app. | `a9c2e80`, `86b9f20` |
| **`nativeMessaging` permission** (`analyzeManifest`) | `warning` | Surfaced from the permission too, native calls hide in minified bundles the source scan attributes imprecisely. | The broker launches the Chrome host when it's installed; Swift of your own goes in the project's `ViaductNativeHooks.swift`, which re-runs keep ([[Build and Install]]). | `a9c2e80` |
| **`navigator.userAgent` Chrome-version sniff** (`UA_CHROME_SNIFF_RE`) | `warning` | Flags only code that captures a version: a `Chrome` or `Chromium` token, its `/`, and a capture group that opens on a digit class (Honey's `/Chrom(e\|ium)\/([0-9]+)\./`). Presence checks (`/Chrome/.test(ua)`, `indexOf(" Chrome/")`), tokens glued to a word, `.` or `-` (URLs such as `github.com/GoogleChrome/`), core-js's V8 version probe and commented-out code don't count (`bbc1e70`). Safari's UA has no `Chrome/` token; the version capture returns null and the dependent feature dies. The shim spoofs a token only in content scripts on http(s) pages, popup/options/background sniffs stay truthful and still fail. | Remove the UA dependency. | `a534d69`, `bbc1e70` |
| **Blocking `webRequest` (per-file)** (`BLOCKING_WEBREQUEST_RE` + `"blocking"` literal) | `warning` `[shimmed]` | Safari ignores the blocking return; listeners still fire as observers. The extension loads; the network-modifying feature degrades. | Migrate to `declarativeNetRequest`. | `aa89a20` |
| **Blocking-`webRequest` content blocker (class-level)** (`scanExtension`) | `error` | For an ad/tracker blocker, blocking **is** the product, an extension that installs but blocks nothing is a misleading failure. Gated narrowly: needs `webRequestBlocking` + a broad host (`<all_urls>` / scheme wildcard) and no DNR, **and** source that registers a `"blocking"` listener on `onBeforeRequest`, `onBeforeSendHeaders` or `onHeadersReceived`. Blocking only `onAuthRequired`, as MV2 password managers and proxy VPNs do, doesn't count (`b9d03fd`). | Convert the extension's DNR build instead (e.g. uBO Lite). | `dbe3442`, `b9d03fd` |
| **Hardcoded `chrome://extensions/shortcuts` or `chrome://settings` link** (`CHROME_SETTINGS_URL_RE`) | `warning` | No such page in Safari; the navigation errors. The shim swallows it, but the author still needs their own "edit in Safari → Settings → Extensions" affordance. | Show the settings hint instead of linking the `chrome://` page. | `f74597a` |
| **`chrome://favicon` / `_favicon` access** (`FAVICON_RE`) | `warning` | No Safari equivalent. | Fetch favicons directly, or drop the favicon UI. | `744822b` |
| **CSP `'unsafe-eval'`** (`analyzeManifest`) | `warning` | Safari rejects `eval` in extension contexts regardless (`'wasm-unsafe-eval'` is fine and not flagged). | Remove `eval()`/`new Function`. | `24424b4` |
| **CSP remote `script-src` origin** (`analyzeManifest`) | `warning` | Safari forbids remote script in extension pages; App Store review rejects it. | Bundle the script locally. | `24424b4`, `1156251` |
| **`background.type:"module"` (MV3)** (`analyzeManifest`) | `warning` `[auto-fixed]` | Causes silent popup failures on Safari/TestFlight. Stripped unless `--keep-module`. | (handled) | `24424b4` |
| **`web_accessible_resources` `use_dynamic_url`** (`analyzeManifest`) | `warning` `[auto-fixed]` | Chrome-only; `getURL()` returns an unservable URL and the resource silently fails to load. | (handled, flag cleared) | `0d9e8e4` |
| **`externally_connectable.ids`** (`analyzeManifest`) | `warning` | ID-based connections don't resolve in Safari. | Use `matches` for web-page messaging. | `24424b4` |
| **`chrome_url_overrides` (newtab / other)** (`analyzeManifest`) | `warning` | Inconsistent/unsupported per platform. | Test on macOS/iOS or drop it. | `24424b4` |
| **Background `setTimeout`/`setInterval`** (`scanJsContent`, background files) | `warning` | Unreliable in suspended Safari background contexts. The background files come from the manifest: `service_worker`, `background.scripts` and the `<script src>` tags of `background.page`, plus their static ES imports (relative to the importing file) and static `importScripts` targets (relative to the worker), whatever they are named (`1a69d9a`). | Use `chrome.alarms`; persist to `storage.local`. | `744822b`, `1a69d9a` |
| **`importScripts()` in the MV3 service worker** (`scanJsContent`) | `info` (static) / `warning` (dynamic) | The SW becomes a module background page where `importScripts` is undefined; static literals are hoisted into `background.html`, dynamic args can't be. (Webpack chunk loaders are recognized and stay `info`.) | Replace dynamic `importScripts(expr)` with static ES imports. | `744822b` |
| **`tabs.connect` (Safari 18 port bug)** (`CONNECT_RE`) | `warning` | Safari 18 breaks iframe ↔ content-script ports. | Use `contentWindow.postMessage` + `runtime.sendMessage`. |, |
| **`storage` permission** (`analyzeManifest`) | `info` | `storage.sync` doesn't sync across iCloud devices (maps to local). Dropped from a `--icloud-sync` conversion. | Convert with `--icloud-sync` (paid Apple Developer team). |, |
| **iOS/iPadOS target caveats** (`scanExtension`, when `platforms` includes iOS) | `info` | Responsive UI required; some APIs (`contextMenus`, `notifications`, `downloads`, `cookies`) are gated; App Store distribution only. | Feature-detect per platform; test on iOS. | `0d9e8e4` |

### No-false-positive guard

Over-flagging is as harmful as under-flagging, a spurious `error` aborts a perfectly convertible extension. The scanner is deliberately conservative about what counts as a real hit (`2cc6c34`):

- **Blocking `webRequest`** requires the literal quoted `"blocking"` token in the `extraInfoSpec`, not the bare word (which appears in comments, CSS classes, and unrelated identifiers).
- **API hits in comments** are skipped: when a `chrome.*` match sits inside a `//` or `/* */` comment, the scan moves on to the next occurrence in the file. Strings and regex literals are skipped while lexing, so a URL's `//` isn't read as a comment, and a hit with more than 2,000 characters of line before it counts as code, because lexing minified megabyte lines loses track and dropped real hits (`007b4ee`).
- **UA sniffs** need a version capture, not a mention of `Chrome/` (row above, `bbc1e70`).
- **Wrongly typed fields** don't crash the analysis: `hostAppFeatures` reads permissions only from a real array, so an object doesn't throw and a string `"downloadsX"` isn't `downloads`; a non-array `rule_resources` is skipped; a non-string `default_locale` is reported as an issue (`c1f1410`).
- **Hardcoded extension URLs** match only the exact 32-char `[a-p]{32}` id form, so `chrome-extension://` joined with a variable isn't flagged.
- **Icon format** is sniffed off the *basename*, so a dot in a directory name (`assets.v2/icon48`) isn't read as a bogus extension.
- **Native `importScripts`** checks run only against the manifest-declared service worker; `importScripts` in a genuine web worker keeps working in Safari and is left alone. Args are extracted with the same balanced-paren scan the converter uses, so webpack's `importScripts(o.p+o.u(t))` isn't truncated at the first inner `)`.
- **A more specific API hit** (`chrome.identity.launchWebAuthFlow`) subsumes the generic namespace hit (`chrome.identity`) so you don't see the duplicate.
- The scan skips its own output dir (`staged_extension`), `node_modules`, `.git`, and `__MACOSX`.

The scan walks the **raw** manifest and source, *before* the converter injects its own shim/polyfill/bridge scripts, so those injected files never produce false "unsupported API" hits.

---

## Output: `--analyze`, `--json`, `--report`

`--analyze` runs the analyzer standalone (no conversion, no Xcode project) and returns exit code `1` when there are blocking issues, `0` otherwise, the same gate a real conversion uses. `--strict` promotes warnings to blocking. See **[[CLI Reference]]** for all flags.

### Terminal (`--analyze`)

`printIssues` groups findings `error → warning → info`, prints each with its `[category]`, location, `[shimmed]`/`[auto-fixed]` badge, message, and `fix`, then a tally line and the verdict:

```
Convertible: no blocking issues.
3 blocking issue(s) (--strict: warnings count as blocking).
```

Below the issues it also previews the manifest rewrites the converter *would* apply (from `summarizeManifestChanges`).

### JSON (`--analyze --json`)

A single object per extension (batch + `--json` is rejected, one extension at a time for parseable output). The `convertible` field **matches the real conversion gate exactly**: `blocking === 0`, where `blocking` already excludes `autoFixed` issues, so a CI consumer can trust it. Built in `cli.ts` → `analyzeOnly`. Only these fields exist:

```json
{
  "name": "My Extension",
  "appName": "MyExtension",
  "bundleId": "com.viaduct.MyExtension",
  "version": "1.2.3",
  "manifestVersion": 3,
  "platforms": "all",
  "counts": { "error": 0, "warning": 2, "info": 3 },
  "autoFixed": 2,
  "shimmed": 1,
  "blocking": 0,
  "convertible": true,
  "removedPermissions": ["idle", "contextMenus"],
  "manifestChanges": [
    "Version `1.2` → `1.2.0` (Apple format).",
    "Background made non-persistent (MV2 → Safari)."
  ],
  "hostAppFeatures": ["nativeMessaging", "proxy"],
  "issues": [
    {
      "severity": "warning",
      "category": "api",
      "message": "Blocking webRequest detected; Safari ignores the blocking return...",
      "file": "background.js",
      "line": 42,
      "fix": "Migrate the blocking rules to declarativeNetRequest rulesets...",
      "shimmed": true
    }
  ]
}
```

On a corrupt archive, a missing manifest, or any other error the analysis hits, JSON mode still emits parseable output rather than a stack trace: `{ "error": "<message>", "convertible": false }`, and in a batch the next input is analyzed (`8cd6fd3`).

An issue that is reported once per extension (the favicon, hardcoded extension URL and chrome://settings checks) carries `"extensionWide": true` (`499b4a6`). The field is optional and absent elsewhere.

`hostAppFeatures` lists what only works through the native handler in the Xcode-built host app, so an extension loaded without one (`--temp-load`) loses it: `"nativeMessaging"` for the `nativeMessaging` permission, `"downloads"` for `downloads` in `permissions` or `optional_permissions`, and `"proxy"` when the manifest declares backend hosts (`deriveProxyHosts`). It is always present, `[]` when nothing applies, and lists each value once in that order (`src/analyze/host-app.ts`).

`appName` is the extension name with spaces and punctuation other than `-`/`_` removed (`deriveAppName`), and `bundleId` is the default `defaultBundleId` gives that name.

`hostAppFeatures` lists what only works through the native handler in the Xcode-built host app, so an extension loaded without one (`--temp-load`) loses it: `"nativeMessaging"` for the `nativeMessaging` permission, `"downloads"` for `downloads` in `permissions` or `optional_permissions` (only when the list is a real array, `c1f1410`), and `"proxy"` when the manifest declares backend hosts (`deriveProxyHosts`) or a static DNR ruleset sets a header Safari forbids (`collectStaticHeaderRules`). It is always present, `[]` when nothing applies, and lists each value once in that order (`src/analyze/host-app.ts`).

With `--baseline`, the payload gains fields and changes no existing one (Viaduct.app reads `issues[].severity/category/message/autoFixed/shimmed` and never passes `--baseline`). See [Baseline](#baseline---baseline-file) below.

### Report file (`--report <file>`)

Writes the report to disk. With `--json` it writes the JSON payload; otherwise it writes the Markdown report (`buildReportMarkdown`), the same document `writeReportFile` drops as **`CONVERSION_REPORT.md`** next to a real conversion's output, so the issue list survives past terminal scrollback (useful for CI logs / handoff). Text the extension controls (its name, version, file paths, messages, fixes and manifest values) is made safe first: line breaks collapse to spaces, Markdown punctuation is escaped, and a code span uses a backtick fence one longer than any run inside it, so a newline in a name can't forge a `Status:` line (`07c6a6b`). The Markdown report leads with a `Status:` line, per-severity counts, a **Removed permissions** section, a **Manifest changes** section, then the grouped issues with `_(shimmed …)_` / `_(auto-fixed)_` tags.

### Baseline (`--baseline <file>`)

An extension with existing Safari debt can't adopt `--analyze` as a pull request gate: every run fails on the same old errors. `--baseline` takes an earlier `--analyze --json` report (typically committed, or written from the base branch) and gates only on what it doesn't list. `src/analyze/baseline.ts` holds the logic; the [[GitHub Action]] is its main consumer.

- **Matching key:** `category` + `message` + `file`. The line is left out on purpose, so an edit above an issue doesn't turn it into a new one. A message that embeds a value (a missing icon's path, an invalid version string) changes when that value does; that reads as one fixed and one new issue, which is what happened. An `extensionWide` issue is only reported for the first file the scan meets, so fixing that file moves it to the next one; once exact matches are used up, it matches its baseline entry in any file and stays known (`499b4a6`). The chrome://settings message is fixed text for the same reason, rather than naming whichever URL the scan met first. A baseline recorded before that change shows that one issue as fixed plus new once.
- **Counting:** matching consumes occurrences. A baseline that lists an issue once covers one current occurrence; a second identical one is new.
- **Gate:** `countBlocking(newIssues, strict)`. Known issues never fail the run, not even under `--strict`, and a new auto-fixed error doesn't block here any more than it does elsewhere. `--force` has no effect on `--analyze`.
- **Bad baseline:** a missing file, invalid JSON, a JSON value that isn't a report object, a report with no `issues` array (including the `{"error": …}` a failed analysis writes) or an issue without a valid `severity`/`category`/`message` exits `2` before any analysis. Treating it as empty would flag all the debt; treating it as covering everything would wave regressions through.
- **Terminal:** each issue gets `[new]` or `[baseline]` after its location, a **Fixed since the baseline** list follows, and the verdict reads `No new blocking issues (N known from the baseline).` or `N new blocking issue(s) not in the baseline.`
- **Markdown (`--report` without `--json`):** new issues carry `_(new)_`, the `Status:` line uses the same baseline wording, and a **Fixed since the baseline** section closes the report.
- **JSON:** every issue gains `"new": true|false`, and a top-level `baseline` object is added. `blocking` and `convertible` keep describing the whole extension, as a convert would see it; the exit code follows `baseline.blocking`.

```json
"baseline": {
  "file": "viaduct-baseline.json",
  "new": 1,
  "known": 4,
  "fixed": 1,
  "blocking": 1,
  "fixedIssues": [
    { "severity": "error", "category": "icons", "message": "Declared icon \"old.png\" is missing…", "file": "manifest.json" }
  ]
}
```

---

## Related

- **[[Manifest Transform]]**: the counterpart that actually applies the rewrites the analyzer previews.
- **[[Runtime Shim]]**: what backs every `[shimmed]` finding (UA spoof, native-messaging broker, storage sync→local, dead-navigation swallowing).
- **[[Safari Quirks]]**: the underlying WebKit/Safari behaviors these checks defend against (per-install origin, `world:"MAIN"` on 18.4+, Safari 18 port bug, PNG-only icons).
- **[[CLI Reference]]**: `--analyze`, `--json`, `--report`, `--baseline`, `--strict`, `--force`.
- **[[GitHub Action]]**: `--analyze --baseline` on every pull request.
- **[[Limitations and FAQ]]**: what can't be shimmed at all (blocking `webRequest` network blocking, favicon access).
