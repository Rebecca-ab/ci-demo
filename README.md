# ci-demo

![CI](https://github.com/Rebecca-ab/ci-demo/actions/workflows/ci.yml/badge.svg)

A small React + Vite app used to practise CI/CD with GitHub Actions.
Live site: https://rebecca-ab.github.io/ci-demo/

## What the pipeline does

```mermaid
flowchart LR
  A[Push or pull request] --> B[CI: install, lint, test, build]
  B -->|passes| C[Merge allowed]
  B -->|fails| D[Merge blocked]
  C --> E[Merge to main]
  E --> F[Deploy: test, build, publish to GitHub Pages]
```

**CI** (`.github/workflows/ci.yml`) runs on every push to `main` and every pull request:

1. Check out the code and set up Node 20, with npm caching
2. `npm ci` installs exactly what the lock file specifies
3. `npm run lint` runs ESLint
4. `npm test` runs the Vitest tests
5. `npm run build` produces the production bundle

**Deploy** (`.github/workflows/deploy.yml`) runs on every merge to `main`. It tests, builds and publishes the `dist` folder to GitHub Pages.

## Branch protection

A ruleset on `main` requires a pull request and a passing `CI / build` check before anything can be merged. A failing test blocks the merge.

## Run it locally

```bash
npm install
npm run lint
npm test
npm run build
npm run dev
```

## What I learned

- Reading a failing CI log to find the failing file and line
- Why `npm ci` is used in pipelines instead of `npm install`
- Why a required check matters: without it, a red pipeline doesn't stop a merge