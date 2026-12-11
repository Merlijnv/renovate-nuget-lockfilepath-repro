# Renovate NuGetLockFilePath reproduction

Minimal repository where NuGet lock files are stored centrally in `_packageslockfiles/`
through `NuGetLockFilePath` in `Directory.Build.props`, instead of next to each `.csproj`.

- `src/ProjectA/ProjectA.csproj`
- `src/ProjectB/nested/ProjectB.csproj`

Without support for `NuGetLockFilePath`, Renovate only looks for `packages.lock.json` next to each
project, so the lock files in `_packageslockfiles/` are never detected or updated when `Newtonsoft.Json`
(pinned to an old version on purpose) is bumped.
