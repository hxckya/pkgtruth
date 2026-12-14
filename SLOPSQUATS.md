# Live slopsquats

_Generated 2026-12-14 by [`scripts/hunt.mjs`](scripts/hunt.mjs). Regenerated weekly._

Garbling rules: scope dropped, dot↔hyphen, hyphen dropped, plugin prefix dropped, `js`
appended (npm); `python-`/`py` prefix added or dropped, digit suffix confusion,
plural/doubled letter, import-name-for-dist-name (PyPI).

Only DANGER verdicts are considered, and only two kinds of evidence are published:
npm's own security placeholders, and deprecation notices that name the real package.
Everything else the CLI would block is counted and withheld — a package that is merely
small or new is not evidence of anything.

## npm

Start from 240 well-known packages, produce the names a model plausibly emits
instead of each one, and run every candidate through pkgtruth. **773 candidates
checked; 263 exist on npm; 105 came back DANGER;** 49 meet the
bar for this page and 56 are withheld.

### A. npm security placeholders — 36

npm removed malicious code published under these names and left a `-security`
placeholder. Anything still installing them is installing the name an attacker chose.

| name | installs / week | garbled from | signals |
|---|---|---|---|
| `crossenv` | 2,063 | `cross-env` | npm security placeholder, impersonates popular package |
| `eslint-js` | 1,499 | `@eslint/js` | npm security placeholder |
| `node.js` | 1,131 | `node` | npm security placeholder |
| `supabase-js` | 1,124 | `@supabase/supabase-js` | npm security placeholder |
| `unused-imports` | 407 | `eslint-plugin-unused-imports` | npm security placeholder, impersonates popular package |
| `mysqljs` | 305 | `mysql` | npm security placeholder, impersonates popular package |
| `nodemailer-js` | 209 | `nodemailer` | npm security placeholder, impersonates popular package |
| `plugin-react` | 88 | `@vitejs/plugin-react` | npm security placeholder, impersonates popular package |
| `types-node` | 73 | `@types/node` | npm security placeholder |
| `icons-material` | 62 | `@mui/icons-material` | npm security placeholder, impersonates popular package |
| `azure-identity` | 37 | `@azure/identity` | npm security placeholder, almost no adoption |
| `sveltejs` | 30 | `svelte` | npm security placeholder, almost no adoption |
| `hookform-resolvers` | 23 | `@hookform/resolvers` | npm security placeholder, almost no adoption |
| `client-s3` | 22 | `@aws-sdk/client-s3` | npm security placeholder, almost no adoption, impersonates popular package |
| `jestjs` | 16 | `jest` | npm security placeholder, almost no adoption |
| `node-pino` | 15 | `pino` | npm security placeholder, almost no adoption |
| `jsdom-js` | 12 | `jsdom` | npm security placeholder, almost no adoption |
| `yupjs` | 12 | `yup` | npm security placeholder, almost no adoption |
| `typescriptjs` | 11 | `typescript` | npm security placeholder, almost no adoption |
| `prettierjs` | 11 | `prettier` | npm security placeholder, almost no adoption |
| `node-prettier` | 11 | `prettier` | npm security placeholder, almost no adoption |
| `vitestjs` | 11 | `vitest` | npm security placeholder, almost no adoption |
| `commander-js` | 11 | `commander` | npm security placeholder, almost no adoption, impersonates popular package |
| `yargs-js` | 10 | `yargs` | npm security placeholder, almost no adoption |
| `inquirer-js` | 10 | `inquirer` | npm security placeholder, almost no adoption |
| `winston-js` | 10 | `winston` | npm security placeholder, almost no adoption |
| `node-winston` | 10 | `winston` | npm security placeholder, almost no adoption |
| `nodemonjs` | 10 | `nodemon` | npm security placeholder, almost no adoption |
| `mocha-js` | 9 | `mocha` | npm security placeholder, almost no adoption, impersonates popular package |
| `cypressjs` | 9 | `cypress` | npm security placeholder, almost no adoption |
| `nanoid-js` | 9 | `nanoid` | npm security placeholder, almost no adoption, impersonates popular package |
| `luxon-js` | 9 | `luxon` | npm security placeholder, almost no adoption |
| `zod-js` | 9 | `zod` | npm security placeholder, almost no adoption |
| `immer-js` | 9 | `immer` | npm security placeholder, almost no adoption, impersonates popular package |
| `rxjs-js` | 8 | `rxjs` | npm security placeholder, almost no adoption, impersonates popular package |
| `jsonwebtoken-js` | 0 | `jsonwebtoken` | npm security placeholder, almost no adoption, impersonates popular package |

### B. Deprecated names whose own notice points elsewhere — 13

Not malicious. Each carries a deprecation message from its own maintainer naming the
package in the third column. The installs are real, and the maintainer has already said
they belong somewhere else.

| name | installs / week | points to | signals |
|---|---|---|---|
| `rollup-plugin-node-resolve` | 991,864 | `@rollup/plugin-node-resolve` | deprecated, impersonates popular package |
| `node-sass` | 819,355 | `sass` | deprecated, impersonates popular package |
| `jest-dom` | 137,916 | `@testing-library/jest-dom` | deprecated, impersonates popular package |
| `typescript-eslint-parser` | 112,212 | `@typescript-eslint/parser` | deprecated, impersonates popular package |
| `react-testing-library` | 76,393 | `@testing-library/react` | deprecated, impersonates popular package |
| `turf` | 29,119 | `@turf/turf` | deprecated, impersonates popular package |
| `babel-macros` | 7,491 | `babel-plugin-macros` | deprecated |
| `socket-io` | 3,807 | `socket.io` | deprecated, impersonates popular package |
| `expressjs` | 639 | `express` | deprecated |
| `auth0-react` | 413 | `@auth0/auth0-react` | deprecated, impersonates popular package |
| `node-tar` | 372 | `tar` | deprecated |
| `node-semver` | 100 | `semver` | deprecated |
| `clerk-nextjs` | 18 | `@clerk/nextjs` | deprecated, almost no adoption |

## PyPI

Start from 124 well-known packages, produce the names a model plausibly emits
instead of each one, and run every candidate through pkgtruth. **1109 candidates
checked; 118 exist on PyPI; 88 came back DANGER;** 2 meet the
bar for this page and 86 are withheld.

PyPI deletes malicious projects outright rather than leaving a placeholder, so a purged
name simply no longer exists and is not listed here. What remains are names that exist,
take real installs, and say in their own metadata that they are not the package you meant.

### A. Deprecated names whose own notice points elsewhere — 2

Not malicious. Each carries a deprecation message from its own maintainer naming the
package in the third column. The installs are real, and the maintainer has already said
they belong somewhere else.

| name | installs / week | points to | signals |
|---|---|---|---|
| `sklearn` | 387,437 | `scikit-learn` | deprecated, impersonates popular package |
| `pytorch` | 38,650 | `torch` | deprecated, impersonates popular package |

## Reproduce

```bash
git clone https://github.com/hxckya/pkgtruth && cd pkgtruth && npm ci
node scripts/hunt.mjs            # writes SLOPSQUATS.md
npx pkgtruth check <name>
npx pkgtruth check -e pypi <name>
```

If a package here is legitimate and wrongly flagged, open an issue — that is exactly the
report this project most wants.
