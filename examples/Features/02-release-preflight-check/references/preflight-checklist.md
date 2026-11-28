# Release Preflight Checklist (`<AppName>`)

Run these gates in order before creating tag `v<Version>` or publishing release artifacts:

1. **Branch & Clean Tree Gate**: Confirm current branch equals `<ReleaseBranch>` and `git status --porcelain` is empty.
2. **Version Sync Gate**: Verify `<VersionSourceFile>` matches the target release version `v<Version>` and `CHANGELOG.md` contains a matching section header.
3. **Tag Collision Gate**: Confirm tag `v<Version>` does not already exist locally or on origin.
4. **Build & Test Gate**: Execute the project's full non-interactive build and test suite after the final commit.
5. **Artifact Sanity Gate**: Ensure no `.env`, local secret files, or untracked build artifacts are staged in release bundles.
