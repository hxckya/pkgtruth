# Live slopsquats

_Generated 2026-12-07 by [`scripts/hunt.mjs`](scripts/hunt.mjs). Regenerated weekly._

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
checked; 263 exist on npm; 111 came back DANGER;** 49 meet the
bar for this page and 62 are withheld.

### A. npm security placeholders — 36

npm removed malicious code published under these names and left a `-security`
placeholder. Anything still installing them is installing the name an attacker chose.

| name | installs / week | garbled from | signals |
|---|---|---|---|
| `eslint-js` | 2,906 | `@eslint/js` | npm security placeholder |
| `crossenv` | 2,405 | `cross-env` | npm security placeholder |
| `node.js` | 1,335 | `node` | npm security placeholder |
| `supabase-js` | 1,261 | `@supabase/supabase-js` | npm security placeholder, impersonates popular package |
| `mysqljs` | 299 | `mysql` | npm security placeholder, impersonates popular package |
| `unused-imports` | 279 | `eslint-plugin-unused-imports` | npm security placeholder |
| `nodemailer-js` | 214 | `nodemailer` | npm security placeholder, impersonates popular package |
| `plugin-react` | 166 | `@vitejs/plugin-react` | npm security placeholder, impersonates popular package |
| `icons-material` | 124 | `@mui/icons-material` | npm security placeholder, impersonates popular package |
| `azure-identity` | 62 | `@azure/identity` | npm security placeholder |
| `hookform-resolvers` | 36 | `@hookform/resolvers` | npm security placeholder, almost no adoption |
| `client-s3` | 27 | `@aws-sdk/client-s3` | npm security placeholder, almost no adoption, impersonates popular package |
| `sveltejs` | 23 | `svelte` | npm security placeholder, almost no adoption |
| `commander-js` | 20 | `commander` | npm security placeholder, almost no adoption, impersonates popular package |
| `types-node` | 19 | `@types/node` | npm security placeholder, almost no adoption |
| `node-pino` | 15 | `pino` | npm security placeholder, almost no adoption |
| `jestjs` | 12 | `jest` | npm security placeholder, almost no adoption |
| `cypressjs` | 7 | `cypress` | npm security placeholder, almost no adoption |
| `zod-js` | 7 | `zod` | npm security placeholder, almost no adoption, impersonates popular package |
| `rxjs-js` | 7 | `rxjs` | npm security placeholder, almost no adoption, impersonates popular package |
| `typescriptjs` | 6 | `typescript` | npm security placeholder, almost no adoption |
| `prettierjs` | 6 | `prettier` | npm security placeholder, almost no adoption |
| `yargs-js` | 6 | `yargs` | npm security placeholder, almost no adoption, impersonates popular package |
| `inquirer-js` | 6 | `inquirer` | npm security placeholder, almost no adoption |
| `immer-js` | 6 | `immer` | npm security placeholder, almost no adoption, impersonates popular package |
| `nodemonjs` | 6 | `nodemon` | npm security placeholder, almost no adoption |
| `node-prettier` | 5 | `prettier` | npm security placeholder, almost no adoption |
| `vitestjs` | 5 | `vitest` | npm security placeholder, almost no adoption |
| `jsdom-js` | 5 | `jsdom` | npm security placeholder, almost no adoption, impersonates popular package |
| `nanoid-js` | 5 | `nanoid` | npm security placeholder, almost no adoption |
| `luxon-js` | 5 | `luxon` | npm security placeholder, almost no adoption |
| `yupjs` | 5 | `yup` | npm security placeholder, almost no adoption |
| `node-winston` | 5 | `winston` | npm security placeholder, almost no adoption |
| `mocha-js` | 4 | `mocha` | npm security placeholder, almost no adoption |
| `winston-js` | 4 | `winston` | npm security placeholder, almost no adoption |
| `jsonwebtoken-js` | 1 | `jsonwebtoken` | npm security placeholder, almost no adoption, impersonates popular package |

### B. Deprecated names whose own notice points elsewhere — 13

Not malicious. Each carries a deprecation message from its own maintainer naming the
package in the third column. The installs are real, and the maintainer has already said
they belong somewhere else.

| name | installs / week | points to | signals |
|---|---|---|---|
| `rollup-plugin-node-resolve` | 948,631 | `@rollup/plugin-node-resolve` | deprecated, impersonates popular package |
| `node-sass` | 812,852 | `sass` | deprecated, impersonates popular package |
| `jest-dom` | 150,806 | `@testing-library/jest-dom` | deprecated, impersonates popular package |
| `typescript-eslint-parser` | 127,190 | `@typescript-eslint/parser` | deprecated, impersonates popular package |
| `react-testing-library` | 56,611 | `@testing-library/react` | deprecated, impersonates popular package |
| `turf` | 27,778 | `@turf/turf` | deprecated, impersonates popular package |
| `babel-macros` | 12,457 | `babel-plugin-macros` | deprecated, impersonates popular package |
| `socket-io` | 4,188 | `socket.io` | deprecated, impersonates popular package |
| `expressjs` | 779 | `express` | deprecated |
| `auth0-react` | 597 | `@auth0/auth0-react` | deprecated, impersonates popular package |
| `node-tar` | 557 | `tar` | deprecated, impersonates popular package |
| `node-semver` | 56 | `semver` | deprecated |
| `clerk-nextjs` | 47 | `@clerk/nextjs` | deprecated, almost no adoption |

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
| `sklearn` | 411,412 | `scikit-learn` | deprecated, impersonates popular package |
| `pytorch` | 39,802 | `torch` | deprecated, impersonates popular package |

## Reproduce

```bash
git clone https://github.com/hxckya/pkgtruth && cd pkgtruth && npm ci
node scripts/hunt.mjs            # writes SLOPSQUATS.md
npx pkgtruth check <name>
npx pkgtruth check -e pypi <name>
```

If a package here is legitimate and wrongly flagged, open an issue — that is exactly the
report this project most wants.
