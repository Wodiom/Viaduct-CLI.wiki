# GitHub Action

A Chrome extension's own repository can check Safari compatibility on every pull request with the viaduct GitHub Action. It runs [`viaduct --analyze`](Analyzer) on a macOS runner, writes the result to the job summary, can post it as a pull request comment, and fails the check when the analysis finds blocking issues. With a baseline it fails only on issues the pull request introduced, so an extension with known Safari problems can still adopt it.

The action lives at the root of the viaduct repo (`action.yml`), so workflows reference it as `Wodiom/Viaduct-CLI@v3`. It analyzes only: no Xcode project, no build, no signing.

---

## Example workflow

`.github/workflows/safari.yml` in the extension's repository:

```yaml
name: Safari compatibility

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write   # only needed for comment: true

jobs:
  safari:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4

      - uses: Wodiom/Viaduct-CLI@v3
        with:
          path: extension                    # the folder holding manifest.json
          baseline: viaduct-baseline.json    # optional, see below
          comment: true
```

Create the baseline once, on a Mac with viaduct installed, and commit it:

```bash
viaduct extension --analyze --json --report viaduct-baseline.json
git add viaduct-baseline.json
```

From then on a pull request fails only when it adds an issue the baseline doesn't list. When you fix issues, or decide to accept new ones, run the same command again and commit the new file. A fixed issue never fails the check, so the baseline can lag behind; the summary lists what was fixed since.

### Comparing against the base branch instead

Without a committed baseline, analyze the pull request's base branch in the same job and use that report:

```yaml
    steps:
      - uses: actions/checkout@v4
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.base_ref }}
          path: .viaduct-base

      # The base branch may have blocking issues of its own; that's what the
      # baseline is for, so its exit code doesn't matter. A failed analysis writes
      # no report, and the next step then exits 2 on the missing baseline.
      - run: npx --yes @wodiom/viaduct .viaduct-base/extension --analyze --json --report "$RUNNER_TEMP/base.json" > /dev/null || true

      - uses: Wodiom/Viaduct-CLI@v3
        with:
          path: extension
          baseline: ${{ runner.temp }}/base.json
```

---

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `path` | `.` | The extension to check, relative to the workspace: an unpacked directory, `.zip`, `.crx` or `.xpi`. |
| `baseline` | (none) | An earlier `viaduct --analyze --json` report. Passed as [`--baseline`](CLI-Reference#analysis): only issues it doesn't list fail the check. |
| `strict` | `false` | `true` passes `--strict`: warnings count as blocking too. With a baseline, only new warnings do. |
| `version` | `latest` | The `@wodiom/viaduct` version installed from npm. Pin it to a release for reproducible checks; `--baseline` needs a version that has it, and 3.1.0 and earlier don't. |
| `comment` | `false` | `true` posts the summary as a pull request comment. Later runs edit that comment instead of adding new ones. Ignored outside pull request events. |
| `token` | `github.token` | The token the comment is posted with. Needs `pull-requests: write`. |

## Outputs

| Output | Meaning |
|---|---|
| `report` | Path of the JSON report viaduct wrote (in `RUNNER_TEMP`), empty when it exited before writing one. Upload it with `actions/upload-artifact` if you want to keep it; the action uploads nothing. |
| `exit-code` | viaduct's exit code: `0` passed, `1` blocking issues or a failed analysis, `2` a usage error such as a malformed baseline. |

---

## What it does, step by step

1. **Checks the runner.** viaduct's npm package is `os: darwin`, so on a Linux or Windows runner the action stops at once with `viaduct needs macOS` and a pointer to `runs-on: macos-latest`. It also needs `node` on `PATH`; GitHub's macOS images ship one.
2. **Installs viaduct** with `npm install --prefix` into a fresh directory under `RUNNER_TEMP`. Nothing is installed globally, and two uses of the action in one job don't share files.
3. **Analyzes** with `viaduct <path> --analyze --json --report <tmp>/report.json`, plus `--baseline` and `--strict` when set. The exit code is kept for the last step, so the summary and comment are written even when the check fails.
4. **Writes the job summary** (`GITHUB_STEP_SUMMARY`) with `action/summary.mjs`: the verdict, the counts, a table of the issues that matter, and the rest folded away. With a baseline the open table is **New issues**; **Known from the baseline** and **Fixed since the baseline** are folded. Without one, errors and warnings are open and info is folded. Tables stop at 50 rows. When viaduct wrote no report (exit `2`), the summary shows the end of its log instead; when the analysis itself failed (no manifest, corrupt archive), it shows that error.
5. **Comments**, when `comment: true` on a pull request. The summary's first line is a hidden marker naming the `path`, `<!-- viaduct-action path="extension" -->`; the action looks for a comment starting with it through `gh api` and edits it, or posts a new one. Checking two extensions in one workflow gives two comments. Pull requests from forks get a read-only token: the comment step then logs a warning and the check result stands on its own.
6. **Fails the step** with viaduct's exit code when it isn't `0`.

Text taken from the extension (messages, file names) is HTML-escaped in the summary and comment, `|` can't break a table and `@` can't mention anyone, since a pull request controls that content.

---

## For contributors

- `action.yml` and `action/summary.mjs` are at the repo root and outside `package.json`'s `files`, so they never ship in the npm tarball; `test/package.test.js` pins that. The action runs from the tag the workflow names (`@v3`), and installs the CLI separately from npm per the `version` input, so the summary script must keep reading reports from older CLI versions: every field it uses is optional.
- `summary.mjs` is plain Node with no dependencies, since nothing is built in the action's checkout. `test/action-summary.test.js` covers the rendering and escaping.
- The JSON report fields it reads are the documented ones ([[Analyzer]], JSON and Baseline sections).
- Tags: `uses: Wodiom/Viaduct-CLI@v3` resolves a `v3` branch or tag. The release tags are `v3.x.y`, and the release steps in `docs/guide.md` end with `git tag -f v3 v<version> && git push -f origin v3` when a release is promoted to `latest`, never for a pre-release (`9ee70b8`). `@v3` resolves only once that has run for a release that contains `action.yml`.

## Related

- [[Analyzer]]: the checks, the blocking gate and the baseline matching rules.
- [[CLI Reference]]: `--analyze`, `--json`, `--report`, `--baseline`, `--strict`.
