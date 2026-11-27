# GitHub Actions Workflows

## ci-cd.yml - Simple SDLC pipeline

```
PR / push -> Build & Test -> Deploy Dev (auto, push only) -> Deploy Prod (main only, manual approval)
```

| Job | Runs on | What it does |
|-----|---------|--------------|
| `build-and-test` | PRs and pushes | `mvn verify` (compile, unit tests, JaCoCo), uploads test reports and the WAR |
| `deploy-dev` | pushes | Downloads the WAR and simulates a deploy to the `dev` environment |
| `deploy-prod` | pushes to `main` | Waits for approval on the `production` environment, then simulates a deploy |

Triggers: push or PR on `main`, `demo-modernized`, `demo-java8-baseline`, plus manual dispatch.
New pushes to the same ref cancel in-progress runs.

### One-time setup

Settings -> Environments:
- `dev` - no protection rules
- `production` - add **Required reviewers**

### Local check

```bash
cd simple-pharmacy-twas-j8-struts-V2
mvn -B verify
```

The Java version is set once in the workflow `env.JAVA_VERSION` and must match `<release>` in `pom.xml`.
