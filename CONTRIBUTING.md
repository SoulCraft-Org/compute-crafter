# Contributing

```mermaid
flowchart LR
  C[Change] --> S[Sign off<br/>git commit -s] --> P[Pull request] --> K{ci / ci-ok} -->|Green| M[Merge]
```

| Change | How |
| --- | --- |
| A figure moved | Read the vendor's own page. Update the figure with the page and today's date, whether in a guide or in [catalog/plans.json](catalog/plans.json). For catalog edits, run `python3 -I tools/catalog.py --format` and `--check` |
| A new provider | Copy the table shape of any file in [guides/](guides/), and add a row to [guides/README.md](guides/README.md). The Guard column names the vendor's own stop at the free limit, and what removes it |
| A new plan | Edit `catalog/plans.json` directly using the field allowlist in [catalog/README.md](catalog/README.md), then run `python3 -I tools/catalog.py --format` and `--check` |
| A sign-in fact moved | Read the vendor's own page. Update its row in `catalog/logins.json` with the page and today's date, keys in the order of `FIELDS` in `tests/logins.test.mjs`. Never add an account, an email or a screenshot |
| Every commit | Sign off with `git commit -s` ([DCO](https://developercertificate.org/)) |
| Every pull request | `ci / ci-ok` must pass. It runs the catalog checks, the unit tests and the voice lint |
| Questions and conduct | Ask through [SUPPORT.md](SUPPORT.md). Every contributor keeps the [code of conduct](CODE_OF_CONDUCT.md) |
