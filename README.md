# sdk_build_dependency

Binary dependency store for the minimod7go mod projects. `Managed/` holds 201 .NET assemblies (about 40 MB, DLL files only) copied from a local install of *Escape from Duckov*, so builds and CI can use them without a game install.

These are third-party game binaries. They are not source code and must not be edited.

## Layout

- `Managed/` - the game's managed assemblies, flat, no subfolders.
- `scripts/sync_managed.sh` - refreshes `Managed/` from a local game install.
- `.github/workflows/release.yml` - on a published GitHub Release, zips `Managed/` into `Managed.zip` and attaches it to the release.
- `.gitea/workflows/sync-main.yml` - keeps GitHub's `main` following the NAS `main`, fast-forward only.

## Refreshing `Managed/`

1. Create an untracked `.env` at the repo root with `MANAGED_SOURCE_DIR=<the game's Managed folder>`.
2. Run `scripts/sync_managed.sh`. It needs `rsync`, and it replaces everything in `Managed/`.
3. Review `git status`, then commit.
4. Publish a GitHub Release. Commit the sync before publishing, because consumers take the source zip of the latest release (see `AGENTS.md`).

There is no build or test step. `.env` is ignored by git and must never be committed.

## License

The repo has no LICENSE file.
