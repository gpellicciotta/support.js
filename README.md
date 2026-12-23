# Javascript Support Library
General-purpose non-UI JavaScript support code, for both client and server-side use.

Published as an npm package on [GitHub Packages](https://github.com/gpellicciotta/support.js/packages/),
licensed under the [MIT License](LICENSE.md); see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Visual design tokens, stylesheets, UI components, and the application shell live in
[`support.webapp`](https://github.com/gpellicciotta/support.webapp).

See also:
- [CHANGELOG](CHANGELOG.md)
- [Documentation Index](docs/index.md)

## Installing
Add a `.npmrc` in the consuming project (or in the user's npm config) pointing the `@gpellicciotta` scope at
GitHub Packages:

```ini
@gpellicciotta:registry=https://npm.pkg.github.com
```

Then install:

```bash
npm install @gpellicciotta/support.js
```

The Dutch and English word lists live in the separate [`@gpellicciotta/support-words.js`](packages/words/README.md) package.

Each module is importable as a subpath, e.g.:

```js
import { CliLogger, Logger } from '@gpellicciotta/support.js/logs.mjs';
import { sendRequest, buildUrl, ApiError, mapError } from '@gpellicciotta/support.js/net.mjs';
import { parseDate, formatDateTime } from '@gpellicciotta/support.js/dates.mjs';
import { StorageAdapter, IndexedDbStorageAdapter } from '@gpellicciotta/support.js/storages.mjs';
import { pagedResult, singlePage } from '@gpellicciotta/support.js/paging.mjs';
```

## Publishing
[publish.yml](.github/workflows/publish.yml) publishes a build of this package to
[GitHub Packages](https://github.com/gpellicciotta/support.js/packages/) whenever a GitHub Release
is published, authenticating with the workflow's own `GITHUB_TOKEN` — no stored secret needs to be configured
in this repo. See `docs/devops.md` for the manual fallback steps and the full release process.
