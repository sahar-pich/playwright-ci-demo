# playwright-ci-demo

Playwright E2E tests running on GitHub Actions, wired the way a real team would use them.

## What this repo shows

| Trigger | When it runs | Why |
| --- | --- | --- |
| `pull_request` | On every PR to `main` | Catch bugs before they reach `main` |
| `push` | After a merge to `main` | Verify `main` with everything merged together |
| `schedule` | Every night at 01:00 UTC | Nightly regression when nobody is waiting |
| `workflow_dispatch` | Manually, from the Actions tab | Run on demand |
| `repository_dispatch` | When another repo sends `deployed-to-staging` | Run the tests right after a deploy |

`main` is protected: a PR can't be merged unless the `test` job passes.

## Run locally

```bash
npm ci
npx playwright install
npx playwright test
```

## Trigger the tests after a deploy

This is the command a development pipeline would run as its last step:

```bash
gh api repos/sahar-pich/playwright-ci-demo/dispatches \
  -f event_type=deployed-to-staging \
  -f "client_payload[base_url]=https://staging.myapp.com"
```

The `base_url` from the payload shows up in the run's log, so you can see which environment the tests ran against.

## TODO

- [ ] Pass `base_url` to Playwright as `BASE_URL`
- [ ] Add a diagram of the full flow
- [ ] Cache Playwright browsers to speed up CI
- [ ] Add a Hebrew version
