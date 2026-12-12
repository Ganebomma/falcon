# Homebrew Install

Falcon is in the `viveky259259/tap` Homebrew tap (macOS, Apple silicon and
Intel), from 0.8.1:

```bash
brew install viveky259259/tap/falcon
```

The formula installs the release binaries:

- `falcon`
- `falcon-flutter` (the same CLI under a name no other tool uses)
- `falcon-lsp`
- `falcon-mcp`

The binaries are not notarized yet.

## Release automation

The release workflow (`.github/workflows/release.yml`, `homebrew` job)
downloads `SHA256SUMS` from the GitHub Release and writes `Formula/falcon.rb`
in the tap with separate macOS ARM64 and x64 archive URLs, via
`scripts/update_homebrew_formula.sh`, then commits and pushes it.

It needs:

1. `HOMEBREW_TAP_TOKEN`: a secret with a token that can push to the tap.
2. Optionally `HOMEBREW_TAP_REPOSITORY`: a repository variable to use a tap
   other than the default `viveky259259/homebrew-tap`.

Without the token the job skips the update with a warning
(`Skipping Homebrew tap update`) instead of failing the release, and the tap
keeps its old formula until it is updated by hand: run the script with
`--tap-dir` pointing at a clone of the tap and push the result.
