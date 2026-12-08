# Setup

<!-- maven-ci-standards:security:start -->
## Security (dependency safety/integrity/freshness)

Run these yourself, this plugin never captures secret values:

```bash
gh secret set OSS_INDEX_USERNAME  # recommended: raises Sonatype OSS Index's anonymous rate limit
gh secret set OSS_INDEX_PASSWORD  # recommended: paired with OSS_INDEX_USERNAME above
```

Also needed for the `vulnerabilities` README badge added in this update (owned by the `badges`
group, but the push step lives in this group's `security-scan.yml`):

```bash
gh secret set GIST_SECRET --repo Security4Media/pgp-keys-map
```

Must be a classic PAT scoped to `gist` only. `vars.GIST_ID` is already set.
<!-- maven-ci-standards:security:end -->
# Setup checklist

Secrets and repo variables that maven-ci-standards-generated workflows need but
that no automation is allowed to set on your behalf. Each feature group
maintains its own section below; re-running that group's `update` or
`reconfigure` command only replaces its own marked region.

<!-- maven-ci-standards:badges:setup-checklist:start -->
## badges

- `vars.GIST_ID`: set (`66377c5eeff246b8cab54ceb1455b5b3`, owned by `s4m-dev-bot`).
- `GIST_SECRET`: set (a PAT of `s4m-dev-bot`, the Gist's owner). Needed because
  the `vulnerabilities` badge reads a computed metric out of a private Gist. To
  rotate it:
  ```
  gh secret set GIST_SECRET --repo Security4Media/pgp-keys-map
  ```
  Must be a classic PAT scoped to `gist` only (not fine-grained, not
  repo-scoped) — `schneegans/dynamic-badges-action` writes to the Gist API,
  which classic PATs cover more simply.
<!-- maven-ci-standards:badges:setup-checklist:end -->
