# Live slopsquats

_Generated 2026-11-30 by [`scripts/hunt.mjs`](scripts/hunt.mjs). Regenerated weekly._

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
checked; 263 exist on npm; 113 came back DANGER;** 49 meet the
bar for this page and 64 are withheld.

### A. npm security placeholders — 36

npm removed malicious code published under these names and left a `-security`
placeholder. Anything still installing them is installing the name an attacker chose.

| name | installs / week | garbled from | signals |
|---|---|---|---|
| `crossenv` | 2,412 | `cross-env` | npm security placeholder, impersonates popular package |
| `supabase-js` | 1,162 | `@supabase/supabase-js` | npm security placeholder |
| `node.js` | 977 | `node` | npm security placeholder |
| `eslint-js` | 923 | `@eslint/js` | npm security placeholder |
| `icons-material` | 301 | `@mui/icons-material` | npm security placeholder |
| `mysqljs` | 270 | `mysql` | npm security placeholder |
| `nodemailer-js` | 189 | `nodemailer` | npm security placeholder, impersonates popular package |
| `unused-imports` | 186 | `eslint-plugin-unused-imports` | npm security placeholder, impersonates popular package |
| `plugin-react` | 178 | `@vitejs/plugin-react` | npm security placeholder, impersonates popular package |
| `azure-identity` | 78 | `@azure/identity` | npm security placeholder |
| `hookform-resolvers` | 29 | `@hookform/resolvers` | npm security placeholder, almost no adoption |
| `sveltejs` | 25 | `svelte` | npm security placeholder, almost no adoption |
| `types-node` | 16 | `@types/node` | npm security placeholder, almost no adoption |
| `commander-js` | 15 | `commander` | npm security placeholder, almost no adoption, impersonates popular package |
| `client-s3` | 12 | `@aws-sdk/client-s3` | npm security placeholder, almost no adoption, impersonates popular package |
| `jestjs` | 12 | `jest` | npm security placeholder, almost no adoption |
| `node-pino` | 11 | `pino` | npm security placeholder, almost no adoption |
| `node-prettier` | 5 | `prettier` | npm security placeholder, almost no adoption |
| `cypressjs` | 5 | `cypress` | npm security placeholder, almost no adoption |
| `mocha-js` | 4 | `mocha` | npm security placeholder, almost no adoption, impersonates popular package |
| `jsdom-js` | 4 | `jsdom` | npm security placeholder, almost no adoption |
| `inquirer-js` | 4 | `inquirer` | npm security placeholder, almost no adoption |
| `winston-js` | 4 | `winston` | npm security placeholder, almost no adoption, impersonates popular package |
| `node-winston` | 4 | `winston` | npm security placeholder, almost no adoption |
| `nodemonjs` | 4 | `nodemon` | npm security placeholder, almost no adoption |
| `typescriptjs` | 3 | `typescript` | npm security placeholder, almost no adoption |
| `prettierjs` | 3 | `prettier` | npm security placeholder, almost no adoption |
| `nanoid-js` | 3 | `nanoid` | npm security placeholder, almost no adoption, impersonates popular package |
| `luxon-js` | 3 | `luxon` | npm security placeholder, almost no adoption, impersonates popular package |
| `zod-js` | 3 | `zod` | npm security placeholder, almost no adoption, impersonates popular package |
| `yupjs` | 3 | `yup` | npm security placeholder, almost no adoption |
| `yargs-js` | 3 | `yargs` | npm security placeholder, almost no adoption |
| `immer-js` | 3 | `immer` | npm security placeholder, almost no adoption |
| `rxjs-js` | 3 | `rxjs` | npm security placeholder, almost no adoption, impersonates popular package |
| `vitestjs` | 2 | `vitest` | npm security placeholder, almost no adoption |
| `jsonwebtoken-js` | 0 | `jsonwebtoken` | npm security placeholder, almost no adoption |

### B. Deprecated names whose own notice points elsewhere — 13

Not malicious. Each carries a deprecation message from its own maintainer naming the
package in the third column. The installs are real, and the maintainer has already said
they belong somewhere else.

| name | installs / week | points to | signals |
|---|---|---|---|
| `node-sass` | 851,575 | `sass` | deprecated, impersonates popular package |
| `rollup-plugin-node-resolve` | 850,824 | `@rollup/plugin-node-resolve` | deprecated, impersonates popular package |
| `jest-dom` | 135,835 | `@testing-library/jest-dom` | deprecated, impersonates popular package |
| `typescript-eslint-parser` | 114,898 | `@typescript-eslint/parser` | deprecated, impersonates popular package |
| `react-testing-library` | 55,403 | `@testing-library/react` | deprecated, impersonates popular package |
| `turf` | 21,613 | `@turf/turf` | deprecated, impersonates popular package |
| `babel-macros` | 21,201 | `babel-plugin-macros` | deprecated, impersonates popular package |
| `socket-io` | 10,700 | `socket.io` | deprecated, impersonates popular package |
| `expressjs` | 727 | `express` | deprecated |
| `node-tar` | 510 | `tar` | deprecated, impersonates popular package |
| `auth0-react` | 138 | `@auth0/auth0-react` | deprecated |
| `node-semver` | 122 | `semver` | deprecated |
| `clerk-nextjs` | 44 | `@clerk/nextjs` | deprecated, almost no adoption |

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
| `sklearn` | 349,104 | `scikit-learn` | deprecated, impersonates popular package |
| `pytorch` | 40,212 | `torch` | deprecated, impersonates popular package |

## Reproduce

```bash
git clone https://github.com/hxckya/pkgtruth && cd pkgtruth && npm ci
node scripts/hunt.mjs            # writes SLOPSQUATS.md
npx pkgtruth check <name>
npx pkgtruth check -e pypi <name>
```

If a package here is legitimate and wrongly flagged, open an issue — that is exactly the
report this project most wants.
