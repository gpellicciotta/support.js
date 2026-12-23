# Changelog

All notable changes to this project are documented here.

> See [change management guidelines](https://github.com/gpellicciotta/dev-guidelines/blob/main/guidelines/change-management-guidelines.md)
> for the versioning and changelog conventions used across projects.

---

## v4.0.1-pre
- Docs: Normalized [LICENSE.md](LICENSE.md) to the shared MIT text and added [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## v4.0.0 [released: 2026-11-23]
- FrontEnd: **[breaking]** Removed `css/` stylesheets and CSS package exports; migrate visual styling to `support.webapp`.
- FrontEnd: **[breaking]** Removed `component.mjs`, `app-view.mjs`, `app-menu.mjs`, `app-action-bar.mjs`, `app-notification-bar.mjs`, `app-internals-view.mjs`, and `home-view.mjs`.
- FrontEnd: **[breaking]** Removed `dialog.mjs`, `collection-editor.mjs`, `reorder.mjs`, `installer.mjs`, and provider logos under `img/`.
- FrontEnd: **[breaking]** Removed DOM helpers from [forms.mjs](src/forms.mjs), keeping `isValidEmailAddress`, `isValidPassword`, and `validPasswordDescription`.
- Docs: **[breaking]** Removed `docs/specs/visual-style-guide.md` and shipped the v4.0.0 `support.webapp` migration table in [client-upgrade-guide.md](docs/specs/client-upgrade-guide.md).

### Migration Guide
- Replace `css/*.css` imports with `support.webapp` base, reset, shell, component, and look stylesheets (`src/css/`).
- Replace `component.mjs`, `app-view.mjs`, `app-menu.mjs`, `app-action-bar.mjs`, and `app-notification-bar.mjs` with `support.webapp` shell and behavior modules.
- Replace `dialog.mjs` and `collection-editor.mjs` with `support.webapp` `dialog.js`, `inline-confirm.js`, and list-editor shell patterns.
- Replace `app-internals-view.mjs` and `home-view.mjs` with shell pages built by each application.
- Replace DOM helpers from [forms.mjs](src/forms.mjs) with `support.webapp` `form.js` and `field.js`; keep pure validators from [forms.mjs](src/forms.mjs).
- Stay on v3.1.0 if your application still depends on `reorder.mjs`, `installer.mjs`, or provider logos under `img/`.
- Consult [client-upgrade-guide.md](docs/specs/client-upgrade-guide.md) (included in the published package under `docs/`) for the complete mapping table.

## v3.1.0 [released: 2026-11-23]
- Build: Pinned support-python v3.3.0 and moved [devops.py](scripts/devops.py) onto its `DevopsCli`, replacing `pack` with `build`.
- Build: Added `devops.py clean` and `versions`, which sets the root and workspace versions and the lock file together.
- Build: Removed the duplicated `_cli_common.py`; [bootstrap-dev-environment.py](scripts/bootstrap-dev-environment.py) now creates `.venv` for the pinned library.
- Build: Ignored `.venv/` and `dist/` in ESLint and Git; `devops.py release` refuses to run for this monorepo.
- Build: Made `devops.py help` describe the project-specific actions and stop advertising the refused `release`.
- BackEnd: Made `parseChangelog` strip bold `**[breaking]**` markers and skip `##` headings without a `v` prefix.
- BackEnd: Added `isPreRelease` to `parseChangelog` releases and a `stripPreSuffix` option that drops `-pre` from `version`.
- FrontEnd: Added static `errorIconSprite`, `errorIconId`, and `waitUIDelayTime` settings to `Component`; defaults are unchanged.
- FrontEnd: Closed the `Component` error title with `</h1>` instead of `</h2>`, which nested the description inside it.
- FrontEnd: Made `isValidEmailAddress` accept plus addressing and top-level domains longer than three letters, like Auth.

## v3.0.0 [released: 2026-10-31]
- BackEnd: [breaking] Renamed package to `@gpellicciotta/support.js` and `redirectToHinolugiAuth` to `redirectToAuth`; default sign-in method is now `auth`.
- BackEnd: [breaking] Changed default `IndexedDbStorageAdapter` database prefix from `hinolugi_counters_user_` to `user_`; pass `dbPrefix` to keep existing data.
- Docs: Removed product-specific branding from documentation, stylesheets, and tour recorder defaults.
- BackEnd: [breaking] Moved Dutch and English word lists to `@gpellicciotta/support-words.js` in `packages/words`; update imports and add the dependency.
- BackEnd: [breaking] Removed the default `IndexedDbStorageAdapter` schema; `open()` now requires the `stores` option or an `onUpgrade` callback.
- BackEnd: [breaking] Removed app-specific entries from `DEFAULT_API_ROUTES` in `app-internals-view.mjs`.
- FrontEnd: [breaking] Removed app-specific selectors from `css/catalogue-view.css` and `css/collection-editor.css`; use `.catalogue-*` and `.collection-editor-*` classes.
- Docs: Removed brand images and replaced the stale task workflow in [devops.md](docs/devops.md) with the `plan` CLI.
- Build: Renamed default branch to `main` and repository to `support.js`.
- Docs: Fixed markdown lint issues and the dead guidelines link in documentation.
- DevEx: [breaking] Replaced Prettier with ESLint Stylistic enforcing Stroustrup braces; `npm run lint` replaces `format:check`.
- DevEx: Migrated unit tests from `node:test` to Vitest, run with `npm test`.
- Build: Moved JavaScript sources from `js/` to `src/`; public import paths are unchanged.
- DevEx: Added [bootstrap-dev-environment.py](scripts/bootstrap-dev-environment.py) and [devops.py](scripts/devops.py) for setup and routine operations.
- Build: Declared Node.js 22 engine, synced `package-lock.json` version.
- BackEnd: Fixed `Matrix` fill-value error message to report the offending row's column count.
- FrontEnd: Refined catalogue item title contrast, action button dark theme styling, and search input layout.

## v2.0.0 [released: 2026-09-19]
- Docs: Documented complete API surface across all JavaScript modules and classes.
- BackEnd: [breaking] Decommissioned monolithic grab-bag and fragmented modules in favor of domain-centric units.
- BackEnd: [breaking] Removed utils.mjs, moving utilities into objects.mjs, strings.mjs, math.mjs, colors.mjs, dates.mjs, and forms.mjs.
- BackEnd: [breaking] Removed http.mjs, errors.mjs, and auth-redirect, consolidating transport and errors into net.mjs.
- BackEnd: [breaking] Removed formutils.mjs, consolidating form validation and loading state helpers into forms.mjs.
- BackEnd: [breaking] Removed domutils.mjs, relocating DOM and animation frame helpers into dom.mjs.
- BackEnd: [breaking] Removed page.mjs, relocating pagination envelopes and navigation helpers into paging.mjs.
- BackEnd: [breaking] Removed log.mjs and cli-log.mjs, consolidating CLI and browser logging into logs.mjs.
- BackEnd: [breaking] Removed offline-storage.mjs and local-usage-tracking.mjs, consolidating storage adapters and usage into storages.mjs.
- Docs: Documented downstream REST client migration instructions in docs/specs/client-upgrade-guide.md.

### Migration Guide
- Update client imports from removed utils.mjs to objects.mjs, strings.mjs, math.mjs, colors.mjs, dates.mjs, or forms.mjs.
- Update client imports from http.mjs, errors.mjs, and hinolugi-auth-redirect.mjs to net.mjs and dates.mjs.
- Update client imports from formutils.mjs, domutils.mjs, and page.mjs to forms.mjs, dom.mjs, and paging.mjs.
- Update client imports from log.mjs, cli-log.mjs, offline-storage.mjs, and local-usage-tracking.mjs to logs.mjs and storages.mjs.
- Consult [client-upgrade-guide.md](docs/specs/client-upgrade-guide.md) for detailed downstream REST client upgrade instructions.

## v1.0.0 [released: 2026-09-19]
- DevEx: Added reusable static dev/test server and Playwright tour recorder in scripts/lib/.
- BackEnd: Added zero-dependency offline storage adapters in js/offline-storage.mjs.
- BackEnd: Added client wire date helpers and uniform pagination helper in js/page.mjs.
- DevEx: Added zero-dependency headless Mock DOM utility in js/mock-dom.mjs for Node unit tests.
- FrontEnd: Extracted 9 shared CSS stylesheets from auth and counters webapps normalized with design tokens.
- FrontEnd: Extended shared UI components with button loading states, formatters, action bars, notifications, and usage tracking.
- FrontEnd: Added visual style guide specification, shared CSS design tokens, and collection editor component.
- DevEx: Added `scripts/extract-release-notes.mjs` and `npm run release-notes` to generate GitHub Release notes from CHANGELOG.md.
- Docs: Fixed Release Process Step 4 to use extracted CHANGELOG.md notes instead of a placeholder `--notes` string.

## v0.83.0 [released: 2026-09-06]
- Docs: Documented release procedures and consumer dependency configuration in devops.md.
- DevEx: Exposed CSS stylesheets and package metadata exports in package.json.
- BackEnd: Added shared REST client HTTP transport and typed error hierarchy modules.
- BackEnd: Added changelog-parser module for parsing repository changelogs into structured release objects.
- FrontEnd: Added app-shell scaffolding modules including AppView, AppInternalsView, AppMenu, HomeView, and Installer.
- Docs: Fixed Release Process to freeze and reopen `-pre` in separate commits, tagging the frozen one.
- BackEnd: Added `component.mjs`'s `Component` base class (SPA DOM lifecycle, overlays, long-running-op
  helper), the missing piece of the `hinolugi-auth`/`hinolugi-counters` framework-core module.
- BackEnd: Added `reset`, `removeValidityMarks`, `validateInputField`, `validateEmailField`,
  `validatePasswordField`, and a `readOnly` toggle to `formutils.mjs`, merging in `hinolugi-auth`'s superset.
- BackEnd: Added `escapeHtml`, `isValidPassword`, and `validPasswordDescription` to `utils.mjs`, completing its
  merge of `hinolugi-auth`/`hinolugi-counters`'s near-duplicate webapp utility functions.
- Docs: Brought `TODO.md`, `CHANGELOG.md`, `docs/`, and `tasks/*.md` in line with the latest dev-guidelines.
- BackEnd: Fixed `log.mjs` logging the raw exception instead of a leveled error event when a handler throws.
- BackEnd: Fixed `fireworks.mjs`'s `stop()` never actually removing its window resize listener.
- BackEnd: Removed dead duplicated code and unused debug/scratch functions across the JS library.
- Docs: Documented previously-undocumented exported functions and classes across the JS library with JSDoc.
- DevEx: Formated all JS source with Prettier; add `npm run format`/`format:check` and enforce it in CI.

## v0.82.0 [released: 2026-09-04]
- JS: Added `js/cli-log.mjs`, a guideline-compliant CLI logging utility API-similar to the `LogLevel`/`Log`
  (Java) and `LogLevel`/`CliLogger` (Python) implementations in the sibling support libraries.
- DevEx: Added an automated publish pipeline (`.github/workflows/publish.yml`) that publishes to GitHub
  Packages on GitHub Release; fix `package.json`'s broken entry point so the package is actually installable.
- Docs: Added missing `LICENSE.md`, `docs/index.md`, `docs/requirements.md`, and `docs/devops.md`; fold the
  stale `docs/dev-notes.md`/`docs/release-notes.md` into the new docs and remove them.
- DevEx: Fixed `package.json`'s `license` field (`ISC` leftover from `npm init`, mismatched the actual MIT
  license) and ship `LICENSE.md` in the published package; ignore `node_modules/` and untrack a stray
  `node_modules/.package-lock.json` file that had been committed by mistake.
