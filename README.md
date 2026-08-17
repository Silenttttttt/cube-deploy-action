# cube-deploy-action

A reusable GitHub Action for deploying [cube-manifest](https://github.com/Silenttttttt/Cubernetes)
apps to a self-hosted k3s cluster. Wraps `cube ship` (cube-manifest's own
build -> apply -> rollout restart/wait, composed into one command) plus a
post-deploy health check as a single step, so every app repo's own
workflow doesn't have to hand-copy the same steps.

This only covers the **deploy** half of CI/CD. Tests stay in each app's own
workflow, since test tooling genuinely differs per app (a Node/Postgres
backend and a static Vite site have nothing in common there) - only the
deploy mechanics are actually identical across every app.

## Requirements

- A self-hosted GitHub Actions runner registered on the calling repo, with
  `cube` (cube-manifest) and `kubectl` on `PATH` and a working kubeconfig.
  Runners are registered per-repository by GitHub - this action does not
  and cannot create one for you. See `Silenttttttt/Cubernetes`'s
  `apps/github-runner/` for the runner image and a generator script for a
  new per-repo runner Deployment.
- The calling workflow must check out the app's code at a path matching
  `app_name` (see usage below) - cube-manifest resolves `<apps_dir>/<app_name>/app.yml`.

## Usage

```yaml
jobs:
  deploy:
    needs: test
    runs-on: [self-hosted, my-app-deploy]
    steps:
      - uses: actions/checkout@v4
        with:
          path: my-app   # must equal app_name below

      - uses: Silenttttttt/cube-deploy-action@main
        with:
          app_name: my-app
          health_check_urls: https://my-app.example.com/,https://my-app.internal/
```

## Inputs

| Input               | Required | Default             | Description |
|---------------------|----------|----------------------|-------------|
| `app_name`          | yes      | -                    | Must match both the checkout `path` and the `apps/<app_name>/app.yml` directory name. |
| `apps_dir`           | no       | `github.workspace`   | Directory containing `<app_name>/app.yml`. |
| `rollout_timeout`    | no       | `120s`               | `kubectl rollout status` timeout, forwarded to `cube ship --rollout-timeout`. |
| `health_check_urls`  | no       | (none, skipped)      | Comma-separated URLs that must return HTTP 200 after deploy. |

No `deployment_name`/`namespace` overrides - `cube ship` always derives the
k8s resource name and namespace from the app's own `app.yml` (same as
every other cube-manifest command), and no real caller of this action has
ever actually needed to override either.

## Scale-to-zero apps

If the app's Deployment is currently at 0 replicas (`min_replicas: 0` and
idle), the rollout-status wait is skipped automatically - there's nothing
running to wait on. The app still picks up the newly-pushed image on its
next real cold start, since every scale-to-zero `app.yml` in this pattern
sets `imagePullPolicy: Always`.
