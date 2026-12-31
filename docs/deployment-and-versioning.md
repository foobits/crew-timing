# Deployment & versioning

## Hosting

The app deploys to **GitHub Pages** at:

https://foobits.github.io/crew-timing/

Repository: `foobits/crew-timing`. Pages source: **GitHub Actions** (not `gh-pages` branch).

## Branch and merge workflow

**Do not push routine changes directly to `main`.** Every production change must go through a pull request. The `main` ruleset requires a pull request and the checks `test` and `Analyze (javascript-typescript)` before merge. Force pushes and deletions of `main` are blocked.

`main` is the release branch: merging a pull request into `main` triggers the **Deploy to GitHub Pages** workflow and updates the live site at the URL above. There is no staging environment. Dependabot auto-merge uses `GITHUB_TOKEN`, which does not start that push deploy; after the pull request is actually merged, the auto-merge workflow dispatches deploy instead (see [Dependabot auto-merge](#dependabot-auto-merge)).

### Required flow

1. Branch from `main` (e.g. `favicon/luc-oar`, `fix/input-validation`).
2. Commit on the feature branch.
3. Push and open a PR using the [pull request template](../.github/pull_request_template.md).
4. Wait for the required checks `test` and `Analyze (javascript-typescript)` on the PR branch. **CI** includes **20/20 E2E** (see [Testing](testing.md)).
5. **Merge the PR into `main`** — deploy runs automatically on merge. For a Dependabot auto-merge, deploy starts from `workflow_dispatch` after the merge lands.

### Do not

- Commit and push directly to `main` for feature work, fixes, or assets (including favicons and config).
- Force-push or delete `main`.
- Merge without green required checks `test` and `Analyze (javascript-typescript)`.

### Exceptions

The `main` ruleset requires a pull request, so a direct commit to `main` is blocked. For a broken deploy, open a revert pull request.

Contributors and automation should use **feature branch → PR → merge**.

## CI workflow

Pull requests run [`.github/workflows/ci.yml`](../.github/workflows/ci.yml). That workflow does **not** deploy.

**Triggers:**

- Pull request
- Manual `workflow_dispatch`

**Concurrency:** `group: ci-${{ github.workflow }}-${{ github.ref }}` with `cancel-in-progress: true`.

### Test job

1. Node.js 22.12 (`actions/setup-node`)
2. `npm ci`
3. Install Playwright browsers (Chromium + WebKit)
4. `npm run test:coverage`
5. `npm run test:e2e`
6. `npm run build`

## CodeQL

Pull requests, pushes to `main`, a weekly schedule, and manual `workflow_dispatch` run [`.github/workflows/codeql.yml`](../.github/workflows/codeql.yml). The check name is `Analyze (javascript-typescript)`. CodeQL does **not** deploy.

## Secret scanning

GitHub **secret scanning** and **push protection** are enabled. Push protection blocks pushes that contain recognized secrets.

## Deploy workflow

File: [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml)

**Triggers:**

- Push to `main` (after a pull request merge)
- Manual `workflow_dispatch`
- `workflow_dispatch` from [Dependabot auto-merge](#dependabot-auto-merge) after a `GITHUB_TOKEN` merge to `main`

**Concurrency:** `group: pages` with `cancel-in-progress: true` — a new push cancels an in-flight deploy.

### Build job

1. Node.js 22.12 (`actions/setup-node`)
2. `npm ci`
3. Install Playwright browsers (Chromium + WebKit)
4. `npm run test:coverage`
5. `npm run test:e2e`
6. `npm run build` with `APP_BUILD_NUMBER: ${{ github.run_number }}`
7. Upload `dist/` as Pages artifact

### Deploy job

- `actions/deploy-pages@v5` → production GitHub Pages environment.

**A failed test blocks deploy.** There is no separate staging environment.

## Dependabot auto-merge

[`.github/workflows/dependabot-auto-merge.yml`](../.github/workflows/dependabot-auto-merge.yml) enables auto-merge on Dependabot pull requests whose highest semver change is minor or patch. Major updates stay open for manual review. Auto-merge waits for the required checks `test` and `Analyze (javascript-typescript)` on `main`.

Enabling auto-merge does not deploy. GitHub does not start the `on.push` deploy when the merge is made with `GITHUB_TOKEN`, and it also does not start a new workflow from the resulting `pull_request` `closed` event. After auto-merge is enabled, the same workflow run waits until that Dependabot pull request is merged to `main`. If `github-actions[bot]` completed the merge, the wait job dispatches [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml) with `workflow_dispatch` so Pages still publishes. If a person merges the Dependabot pull request, the push trigger starts deploy and the wait job skips the dispatch. Only the dispatch job has `actions: write`.

## Build version label

Footer shows: `v{major}.{minor}.{run} · YYYY-MM-DD`

| Part | Source |
|------|--------|
| major.minor | `package.json` version (`1.0.x` → `1.0`) |
| run | GitHub Actions `github.run_number` at build time |
| date | UTC date at build (`__BUILD_DATE__`) |

Local dev builds show `v1.0.0-dev · …` (no `APP_BUILD_NUMBER`).

Implementation:

- `src/app/resolve-app-version.ts` — semver logic
- `vite.config.ts` — injects `__APP_VERSION__`
- `.github/workflows/deploy.yml` — sets env var on build step

Bump `major`/`minor` in `package.json` when starting a new release line; routine PRs do not need manual version bumps.

## PWA updates

- Service worker precaches hashed assets from `dist/`.
- `registerType: "autoUpdate"` — clients pick up new SW when online.
- Operators confirm deploy via footer build label (hard refresh or reopen PWA if cached).

## Fork setup

Enable **Settings → Pages → Source: GitHub Actions** and run the workflow on your default branch.

## Re-running a failed/cancelled deploy

If a run is cancelled (concurrency or manual):

```bash
gh workflow run deploy.yml --ref main
```

Verify at `gh run list --branch main`.

## Related docs

- [Testing](testing.md) — what CI and CodeQL run before merge
- [Tech stack](tech-stack.md) — Vite build details
