# Live slopsquats

_Generated 2026-12-21 by [`scripts/hunt.mjs`](scripts/hunt.mjs). Regenerated weekly._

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
checked; 263 exist on npm; 107 came back DANGER;** 49 meet the
bar for this page and 58 are withheld.

### A. npm security placeholders — 36

npm removed malicious code published under these names and left a `-security`
placeholder. Anything still installing them is installing the name an attacker chose.

| name | installs / week | garbled from | signals |
|---|---|---|---|
| `eslint-js` | 2,521 | `@eslint/js` | npm security placeholder |
| `crossenv` | 1,827 | `cross-env` | npm security placeholder, impersonates popular package |
| `node.js` | 943 | `node` | npm security placeholder |
| `supabase-js` | 314 | `@supabase/supabase-js` | npm security placeholder, impersonates popular package |
| `unused-imports` | 302 | `eslint-plugin-unused-imports` | npm security placeholder, impersonates popular package |
| `mysqljs` | 262 | `mysql` | npm security placeholder, impersonates popular package |
| `nodemailer-js` | 230 | `nodemailer` | npm security placeholder |
| `azure-identity` | 141 | `@azure/identity` | npm security placeholder |
| `plugin-react` | 101 | `@vitejs/plugin-react` | npm security placeholder |
| `icons-material` | 84 | `@mui/icons-material` | npm security placeholder, impersonates popular package |
| `sveltejs` | 62 | `svelte` | npm security placeholder |
| `types-node` | 59 | `@types/node` | npm security placeholder |
| `commander-js` | 24 | `commander` | npm security placeholder, almost no adoption, impersonates popular package |
| `client-s3` | 19 | `@aws-sdk/client-s3` | npm security placeholder, almost no adoption, impersonates popular package |
| `node-pino` | 17 | `pino` | npm security placeholder, almost no adoption |
| `hookform-resolvers` | 11 | `@hookform/resolvers` | npm security placeholder, almost no adoption |
| `jestjs` | 10 | `jest` | npm security placeholder, almost no adoption |
| `zod-js` | 7 | `zod` | npm security placeholder, almost no adoption, impersonates popular package |
| `immer-js` | 7 | `immer` | npm security placeholder, almost no adoption, impersonates popular package |
| `typescriptjs` | 6 | `typescript` | npm security placeholder, almost no adoption |
| `jsdom-js` | 6 | `jsdom` | npm security placeholder, almost no adoption, impersonates popular package |
| `rxjs-js` | 6 | `rxjs` | npm security placeholder, almost no adoption, impersonates popular package |
| `prettierjs` | 5 | `prettier` | npm security placeholder, almost no adoption |
| `mocha-js` | 5 | `mocha` | npm security placeholder, almost no adoption, impersonates popular package |
| `yargs-js` | 5 | `yargs` | npm security placeholder, almost no adoption |
| `winston-js` | 5 | `winston` | npm security placeholder, almost no adoption |
| `nodemonjs` | 5 | `nodemon` | npm security placeholder, almost no adoption |
| `node-prettier` | 4 | `prettier` | npm security placeholder, almost no adoption |
| `vitestjs` | 4 | `vitest` | npm security placeholder, almost no adoption |
| `cypressjs` | 4 | `cypress` | npm security placeholder, almost no adoption |
| `luxon-js` | 4 | `luxon` | npm security placeholder, almost no adoption, impersonates popular package |
| `yupjs` | 4 | `yup` | npm security placeholder, almost no adoption |
| `node-winston` | 4 | `winston` | npm security placeholder, almost no adoption |
| `nanoid-js` | 3 | `nanoid` | npm security placeholder, almost no adoption, impersonates popular package |
| `inquirer-js` | 3 | `inquirer` | npm security placeholder, almost no adoption |
| `jsonwebtoken-js` | 1 | `jsonwebtoken` | npm security placeholder, almost no adoption, impersonates popular package |

### B. Deprecated names whose own notice points elsewhere — 13

Not malicious. Each carries a deprecation message from its own maintainer naming the
package in the third column. The installs are real, and the maintainer has already said
they belong somewhere else.

| name | installs / week | points to | signals |
|---|---|---|---|
| `rollup-plugin-node-resolve` | 995,301 | `@rollup/plugin-node-resolve` | deprecated, impersonates popular package |
| `node-sass` | 995,200 | `sass` | deprecated, impersonates popular package |
| `jest-dom` | 145,768 | `@testing-library/jest-dom` | deprecated, impersonates popular package |
| `typescript-eslint-parser` | 96,184 | `@typescript-eslint/parser` | deprecated, impersonates popular package |
| `react-testing-library` | 65,209 | `@testing-library/react` | deprecated, impersonates popular package |
| `turf` | 29,361 | `@turf/turf` | deprecated, impersonates popular package |
| `babel-macros` | 8,654 | `babel-plugin-macros` | deprecated |
| `socket-io` | 3,048 | `socket.io` | deprecated, impersonates popular package |
| `expressjs` | 701 | `express` | deprecated |
| `auth0-react` | 640 | `@auth0/auth0-react` | deprecated, impersonates popular package |
| `node-tar` | 505 | `tar` | deprecated, impersonates popular package |
| `node-semver` | 149 | `semver` | deprecated |
| `clerk-nextjs` | 17 | `@clerk/nextjs` | deprecated, almost no adoption |

## PyPI

Start from 124 well-known packages, produce the names a model plausibly emits
instead of each one, and run every candidate through pkgtruth. **1109 candidates
checked; 118 exist on PyPI; 89 came back DANGER;** 2 meet the
bar for this page and 87 are withheld.

PyPI deletes malicious projects outright rather than leaving a placeholder, so a purged
name simply no longer exists and is not listed here. What remains are names that exist,
take real installs, and say in their own metadata that they are not the package you meant.

### A. Deprecated names whose own notice points elsewhere — 2

Not malicious. Each carries a deprecation message from its own maintainer naming the
package in the third column. The installs are real, and the maintainer has already said
they belong somewhere else.

| name | installs / week | points to | signals |
|---|---|---|---|
| `sklearn` | 396,473 | `scikit-learn` | deprecated, impersonates popular package |
| `pytorch` | 39,905 | `torch` | deprecated, impersonates popular package |

## Reproduce

```bash
git clone https://github.com/hxckya/pkgtruth && cd pkgtruth && npm ci
node scripts/hunt.mjs            # writes SLOPSQUATS.md
npx pkgtruth check <name>
npx pkgtruth check -e pypi <name>
```

If a package here is legitimate and wrongly flagged, open an issue — that is exactly the
report this project most wants.
