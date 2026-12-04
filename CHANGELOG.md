# Changelog

All notable changes are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [0.4.2] - 2026-12-04

### Security

- Close two Dependabot alerts on `minimatch` (a high-severity quadratic compile time and a medium-severity `escape()` mismatch), both in dev tooling with nothing in the deployed page. The `minimatch` override is removed: ESLint and typescript-eslint now accept the patched release, so the lockfile resolves 11.0.10 without it. The `re2js` and `katex` overrides stay.

## [0.4.1] - 2026-11-24

### Changed

- The published Dependabot table now names the vulnerable package, its ecosystem and the severity for alerts of public repos, even with `ALERT_DETAILS=false`. Alerts of private repos still keep only number and link, and no advisory text, paths or secret types are published. The second column is now "Package" (was "Alert"), and malware alerts now carry their severity. The report types and the runtime parser now cover these fields.

## [0.4.0] - 2026-11-24

### Added

- A "Dependabot alerts" table listing every open alert, most severe first, with the repo, package (or alert number when details are off), ecosystem and severity. Malware alerts are tagged, also when alert details are off. If a repo's alerts could not be read, an empty table says so instead of reporting no alerts.

## [0.3.1] - 2026-11-10

### Changed

- Updated the dev tooling to Stylelint 18 and `stylelint-config-standard` 41. The two must move together, because the config's peer range only accepts the matching Stylelint major.

## [0.3.0] - 2026-11-03

### Added

- Sort any table column ascending, descending, or back to the original order by clicking its header.
- An empty state for tables with no rows ("No open issues.", "No failed workflows."), so an empty table no longer looks broken. Their headers are plain text, since there is nothing to sort.

### Changed

- Every value in the repo table now links to its page: open PRs, open issues and failed workflows join the branch and alert counts. The repo, workflow, branch and run in the other tables link too.
- A failed run without a branch name shows no branch link.
- The Branches column is now the last column of the repo table.
- The explanation of dashes, "Not checked", "Error" and "?" moved below the repo table.

## [0.2.1] - 2026-11-02

### Security

- Close three Dependabot alerts in dev tooling (nothing in the deployed page) with npm `overrides` to the patched versions: `minimatch` 11.0.1 (denial of service, used by ESLint), `re2js` 2.8.7 (denial of service, used by markdownlint) and `katex` 0.18.2 (prototype pollution, pulled in by markdownlint). No release of the packages that depend on them allows the fixed versions yet.

## [0.2.0] - 2026-11-02

### Changed

- Move to Node.js 26.13.0, the current LTS (Lithium), from 24.22.2: `.nvmrc`, `engines`, `packageManager` (npm 11.20.0) and `@types/node` 26. Contributors need Node 26.

## [0.1.2] - 2026-11-02

### Changed

- Put `@types/node` back on the 24 line (24.19.2), so the types match the Node 24 the project runs on. Dependabot now ignores `@types/node` major bumps.

## [0.1.1] - 2026-11-02

### Changed

- Bump `@types/node` from 24.19.2 to 26.6.6 (dev dependency).

## [0.1.0] - 2026-11-02

### Added

- Project baseline: strict linters (ESLint, Stylelint, html-validate, markdownlint, ShellCheck), Husky hooks, CI with a 100% coverage gate and Lighthouse, release workflow, Dependabot, and the standard documentation set.
- Dashboard logic as a tested TypeScript module in `src/`, built into one bundle with esbuild.
- Design system (`design-system/`) with tokens, a stat tile, a data table, and a showcase page.
- Dependabot, code scanning, and secret scanning alert counts on the dashboard, with a tile and a column for each.
- `ALERT_DETAILS` environment variable; the workflow sets it to `"false"` so the published data contains only the number and link of each alert, and no error text or workflow file paths.
- `scripts/verify-report.mjs`, a gate that stops an empty or incomplete report from being deployed, a warning on the page when the data is older than 36 hours, and `schema_version` in `data.json` with a runtime check (`src/parse.ts`) in the page.
- Retries (`MAX_ATTEMPTS`, `RETRY_DELAY`) for GitHub rate limits and server errors, and `collection_errors` per repo so failed requests show as "?" instead of 0.
- Collector tests that run `gh-repo-report.sh` against a stubbed `gh`, including the privacy filters.
- `EXCLUDE_REPOS` environment variable (fed from a repository secret) to leave repositories out of the report.

### Changed

- The collector now also reports code scanning and secret scanning alerts, looks at completed runs on the default branch only (cancelled and skipped runs no longer hide a failure), skips Dependabot's own update runs, and skips forks and archived repos by default. Rate limits are no longer reported as missing permissions.
- Settings that are set but empty (`INCLUDE_PRIVATE`, `ALERT_DETAILS`) now fail closed instead of publishing everything.
- The release gate also covers the collector, the page, the design system and the report workflow.
- The page shell, styles, and script moved out of one inline `index.html` into `site/`, `src/`, and `design-system/`.
- The report workflow builds the site before collecting data and deploys `dist/`; `INCLUDE_FORKS` and `INCLUDE_ARCHIVED` are now `"false"`.

### Fixed

- A failing branches, pull requests, or issues API call no longer aborts the whole report; only that field falls back to empty.
- A run with no repositories left after filtering no longer crashes; it writes an empty report.
- The report workflow no longer exposes `REPORT_TOKEN` to `npm ci` and the build, and no longer cancels a run in progress.
