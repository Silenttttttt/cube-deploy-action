# cube-deploy-action

A reusable GitHub Action for deploying [cube-manifest](https://github.com/Silenttttttt/Cubernetes)
apps to a self-hosted k3s cluster. Wraps `cube build` -> `cube apply` ->
`kubectl rollout` -> post-deploy health checks as a single step, so every
app repo's own workflow doesn't have to hand-copy the same four steps.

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
| `deployment_name`    | no       | `app_name`           | k8s Deployment name to roll out, if it differs from `app_name`. |
| `namespace`          | no       | `dev`                | k8s namespace. |
| `rollout_timeout`    | no       | `120s`               | `kubectl rollout status` timeout. |
| `health_check_urls`  | no       | (none, skipped)      | Comma-separated URLs that must return HTTP 200 after deploy. |

## Scale-to-zero apps

If the app's Deployment is currently at 0 replicas (`min_replicas: 0` and
idle), the rollout-status wait is skipped automatically - there's nothing
running to wait on. The app still picks up the newly-pushed image on its
next real cold start, since every scale-to-zero `app.yml` in this pattern
sets `imagePullPolicy: Always`.
