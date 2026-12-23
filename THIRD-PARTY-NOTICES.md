# Third-Party Notices
Javascript Support Library includes or depends on the third-party components below.
Each component stays under its own license terms, not under this repository's license.

## Bundled Components
This repository includes no third-party components.

## Runtime Dependencies
Packages installed by a package manager when the project is built or run.

### npm
[package.json](package.json) installs these development packages; the published package has no dependencies.

| Package                  | Version  | License | Source                                                        |
| :----------------------- | :------- | :------ | :------------------------------------------------------------ |
| @eslint/js               | ^10.0.1  | MIT     | [npm](https://www.npmjs.com/package/@eslint/js)               |
| @stylistic/eslint-plugin | ^5.10.0  | MIT     | [npm](https://www.npmjs.com/package/@stylistic/eslint-plugin) |
| eslint                   | ^10.14.0 | MIT     | [npm](https://www.npmjs.com/package/eslint)                   |
| globals                  | ^17.13.0 | MIT     | [npm](https://www.npmjs.com/package/globals)                  |
| vitest                   | ^5.0.5   | MIT     | [npm](https://www.npmjs.com/package/vitest)                   |

### Python
Development packages that [bootstrap-dev-environment.py](scripts/bootstrap-dev-environment.py) installs from [requirements.txt](scripts/requirements.txt).

| Package        | Version | License | Source                                                            |
| :------------- | :------ | :------ | :---------------------------------------------------------------- |
| support-python | 3.3.0   | MIT     | [support.python](https://github.com/gpellicciotta/support.python) |
| pytest         | >=7.4   | MIT     | [PyPI](https://pypi.org/project/pytest/)                          |
