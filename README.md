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

## review-markers

Fails if any file tracked in git has text that matches a regular expression, such as a marker for work that is
unfinished or needs special review.

```yaml
- uses: actions/checkout@<commit> # <version>
- uses: yipy-io/public-actions/review-markers@<commit> # <version>
  with:
    pattern: "[C]HECK THIS|[N]OT DONE"
    ignore: | # optional: files and folders that only mention a marker
      docs/conventions
      CONTRIBUTING.md
```

`pattern` is one extended regular expression, and it's case-sensitive. Use `|` to look for more than one marker.

- The workflow file gets checked too, so a plain `CHECK THIS` would match its own line. Put one letter in brackets to
  avoid that: `[C]HECK THIS` still finds `CHECK THIS`, but doesn't match itself.
- Escape brackets that are part of the marker: `CHECK\[ME\]`. Without the backslashes it's a different pattern, which
  finds nothing and passes.

## Using an action

Pin it to a commit, with the version in a comment, like any other action. A tag can be moved to different code, but a
commit can't. Dependabot updates both.

## Releasing

After merging to `main`, publish a GitHub release with the next version, like `v1.1.0`. Dependabot then opens a pull
request in each repository that uses the actions, and nothing changes there until it's merged.
