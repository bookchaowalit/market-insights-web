# Runbook

The site is static and shows fixtures only: no login, no database, no user data. If it is down, nothing else stops.

- **Live:** https://bookchaowalit.github.io/market-insights-web/ (GitHub Pages)
- **Owner:** bookchaowalit

## Is it up?

```bash
bash scripts/deploy-smoke.sh https://bookchaowalit.github.io/market-insights-web
```

It opens the dashboard and `stocks.html`, reads the commit that is live and checks that the page is on fixtures.

## Release

1. Merge to `main`. CI runs; when it passes, the `Pages deploy` workflow publishes that commit.
2. The `deploy-smoke` job checks the live site for that commit. A red job means the new version is not confirmed.

To publish the current `main` again without a change:

```bash
gh workflow run pages.yml -R bookchaowalit/market-insights-web --ref main
```

## Way back

Revert the bad commit through a pull request. The merge publishes the earlier state by the same path, with the same checks:

```bash
git switch -c revert-bad-release origin/main
git revert --no-edit <bad commit>
```

For a merge commit add `-m 1`. There is no data to restore. The site stays on the bad version until CI and the deploy
have finished, so run the check above afterwards.

## Logs

- Build and deploy: `gh run list -R bookchaowalit/market-insights-web --workflow pages.yml`
- Errors in the browser: Sentry project `market-insights-web`, only once the repository variable `SENTRY_DSN` is set.
  Until then nothing is reported.
