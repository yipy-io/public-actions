# public-actions

GitHub Actions shared by Yipy's repositories.

This repository is public so that our public repositories can use it too. Never put a secret, a customer's name, or
internal details (hosts, configuration, code, etc.) in it. Those belong in private repositories.

## gitleaks

Fails if there's a secret anywhere in the repository's git history.

```yaml
- uses: actions/checkout@<commit> # <version>
  with:
    fetch-depth: 0 # gitleaks scans every commit
- uses: yipy-io/public-actions/gitleaks@<commit> # <version>
```

## Using an action

Pin it to a commit, with the version in a comment, like any other action. A tag can be moved to different code, but a
commit can't. Dependabot updates both.

## Releasing

After merging to `main`, publish a GitHub release with the next version, like `v1.1.0`. Dependabot then opens a pull
request in each repository that uses the actions, and nothing changes there until it's merged.
