# CI/CD with GitHub Actions

> Personal lab project built for learning and demonstration. It contains no employer code, data or configuration.

Every push and pull request runs tests. On `main`, the pipeline builds an image, scans it, pushes it to GitHub Container Registry, then deploys it with a rolling update to a temporary kind cluster and smoke tests it.

```
test -> build + scan + push -> deploy + smoke test
```

## Run it

```bash
pip install -r requirements-dev.txt
pytest
```

## Limits
The deploy target is a throwaway cluster inside the runner, so no cloud account is needed. Blue/green and canary releases are not covered here.
