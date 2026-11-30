## Deploying

1. Settings → Pages → Source: **GitHub Actions** (not "Deploy from a branch").
2. Push to `main`. `.github/workflows/deploy-pages.yml` stages only `*.html` and publishes.
3. Live at `https://zettabyte8.github.io/Cool-power-core-Claudia-web-interface-/`

Without step 1 the workflow runs and then fails at the deploy job.