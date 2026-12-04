# Development

The tests are stdlib only, no framework. From a clone of the repo:

```
python3 -m unittest discover -s tests
```

Smoke coverage: the script imports and builds its parser, the formatters
behave, the extras filter skips by convention, `--undo` reads the ledger
correctly, and every `--auto` gate is pinned at the value
[documented](how-it-decides.md#unattended-tagging). CI runs the same suite on
every push; the `.github` workflow, which CodeFloe and GitHub both run, covers
Python 3.11, 3.12 and 3.15.

## Releases

Pushing a `v*` tag to CodeFloe or GitHub runs `.github/workflows/release.yml`,
which creates that host's release and attaches `audio-lang-tagger.py`. The
CodeFloe release is the install channel: the README names it by version,
because Forgejo has no `releases/latest/download` link. Nothing on `main`
reaches users until it is tagged and the README names the tag. A stable
`__version__` fails the test suite until the README's install URL names it, so
the bump goes in the same commit.

The workflow fails, and publishes nothing, when the tag does not match
`--version`. Bump `__version__` in `audio-lang-tagger.py` first, without the
leading `v`.

The release notes are the tag's `## vX.Y.Z` section of `CHANGELOG.md`, not the
tag message. Add the section in the same commit as the version bump: the test
suite fails while `__version__` has none, so CI stops the release before the
tags are signed.

A beta is the same signed `vX.Y.Z` / `vX.Y.Z-public` routine with a `-beta.N`
suffix on the version: `__version__ = "1.9.0-beta.1"`, tagged
`v1.9.0-beta.1`. Any tag containing `-` becomes a pre-release, which
`releases/latest` skips and the README never names, so testers fetch it by
tag (README, Testing a beta)
while everyone else stays on the last stable release. Ship the final as
`v1.9.0` once the beta holds.
