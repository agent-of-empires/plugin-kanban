# Releasing

Release Please opens a PR with the next version and changelog. If GitHub
requests approval to run the bot's checks, select **Approve workflows to run**
on the latest commit. Review the versions and changelog and merge after CI passes.

The merge tags the release commit and creates a draft. The `release` environment
applies before publication. GitHub Actions checks that exact commit, then
uploads the release assets and publishes. If checks or upload fail, retry the
unpublished draft with `gh workflow run release.yml --ref main -f tag=vX.Y.Z`.
Do not move release tags.
If GitHub refuses to publish an older draft after workflow files changed on
`main`, leave it unpublished and ask a maintainer to review the pinned release.

The post-release job uses the existing `AOE_FEATURED_PR_TOKEN` to open a PR in
Agent of Empires pinning this version in `plugins/featured.toml`. If the token
is unset, pin the released tree by hand. The plugin is installable at this
version once the pin merges.

The release PR keeps `package.json`, `package-lock.json` and `aoe-plugin.toml`
in sync. Publication checks the committed `dist/` and includes the tree hash,
minimum AoE version, source archive and SHA-256. The tree hash comes from
`AOE_HASH_TOOL`, verified with `AOE_HASH_TOOL_SHA256` in the release workflow.
Bump both together when core changes the hash algorithm.
