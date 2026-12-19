# Repository layout and process

## Status

Pre-release. Working tree changes exist locally for acceptance testing. No
application code is committed and no releases are published until the owner
approves the tested artifacts.

## Uniform requirements

- License: GPL-3.0. Preserve upstream notices and attribution (see NOTICE.md).
- No upstream trademarks, logos or app icons are reused.
- Two supplied icons only; all other icon variants removed.
- Branding face: modern didone (SIL OFL). All other fonts stay upstream defaults.
- Builds must be reproducible from the tagged source.

## Release procedure (after approval)

1. Commit the verified working tree with a signed, Conventional Commit message.
2. Tag with `vMAJOR.MINOR.PATCH` and push the tag.
3. Attach the tested APKs / desktop binary to the GitHub release.
4. Update CHANGELOG.md and README.md in the same commit.
