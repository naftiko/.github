# Badges deploy

Pushes badge JSON files to the `badges` branch of the calling repository. A rejected push (a
concurrent run pushed first) is retried up to 15 times: random wait, fetch, rebase, push. On a clash
on the same file, the latest run wins. Tuning (env of `deploy.sh`): `MAX_ATTEMPTS` (15) and
`RETRY_DELAY` (2 s, base of the wait; the window grows by that much per attempt).

A `concurrency` group is not an alternative: GitHub keeps one running and one pending job per
group and cancels the others, so a pending run silently loses its badges and PR comment.

Pin by commit SHA. The caller's workflow needs `contents: write`.

```yaml
- uses: naftiko/.github/.github/actions/deploy-badges@<sha> # naftiko/.github#<PR>
  with:
    source-dir: badges-output   # default
```

Tests (offline, bash + git): `bash .github/actions/deploy-badges/tests/run-tests.sh`
