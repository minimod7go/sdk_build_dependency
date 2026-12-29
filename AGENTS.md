# sdk_build_dependency

## Project overview

`sdk_build_dependency` (minimod7go org) is not a code project. It is a binary dependency store: the `Managed/` folder holds 201 tracked .NET assemblies copied from the "Escape from Duckov" game install (Unity `Managed` directory: `Assembly-CSharp.dll`, `TeamSoda.Duckov.Core.dll`, `ItemStatsSystem.dll`, `UnityEngine.CoreModule.dll`, `UniTask*.dll`, `Unity.TextMeshPro.dll`, DOTween, Odin, and others, about 40 MB in total). The known consumers, `Ducky.Sdk` and `SuperDucky.Connector`, fetched them with `scripts/fetch_build_dependency.sh`, which downloads the latest GitHub release (its `zipball_url`, i.e. the source zip at the release tag, not the `Managed.zip` asset) into a git-ignored `./Managed/`, so builds and CI do not need a game install. Both now live in `Minimod7go.DuckyMods`, which builds against a local game install and has no copy of that script; whether the CI of the old repositories still downloads from here was not verified. The README is the human overview. The repo has no LICENSE file.

These DLLs are third-party and game-vendor binaries. Do not modify, decompile-and-rewrite or "clean up" them.

## Repository layout

- `Managed/` - the game's managed assemblies, flat, DLL files only (no non-DLL files, no subfolders).
- `scripts/sync_managed.sh` - refreshes `Managed/` from a local game install.
- `.github/workflows/release.yml` - on a published GitHub Release, zips `Managed/` into `Managed.zip` and attaches it to that release (`softprops/action-gh-release@v1`).
- `.gitea/workflows/sync-main.yml` - keeps GitHub's `main` following the NAS `main`, fast-forward only.
- `.gitignore` - ignores `.env` and `.deja/` (local agent-session export).

## Build / test / run

There is no build, test or package manifest. The only runnable piece is the sync script:

```bash
scripts/sync_managed.sh
```

It requires a local, untracked `.env` at the repo root that defines `MANAGED_SOURCE_DIR` (path to the game's source `Managed` folder). The script exits if `.env` or the variable is missing. It then deletes everything inside `Managed/` and runs `rsync -av --delete` from the source into `Managed/` (needs `rsync`). It is destructive to the working copy of `Managed/`, so run it only when you intend to update the assemblies. Never read, print or commit `.env`.

## Conventions

- Release tags use the `v` prefix (e.g. `v1.3.14`). Version-bump commits use the bare number as the message (e.g. `1.3.14`). What the number tracks (game version or otherwise) is not verified here.
- Releases are cut as GitHub Releases; the workflow then attaches `Managed.zip`. The consumers' fetch script uses the latest release's source zipball, so the latest release tag must contain a committed, up-to-date `Managed/`.
- Update flow (derived from the script and workflow): run `scripts/sync_managed.sh` against the new game install, review `git status`, commit, then publish a GitHub Release so the workflow attaches `Managed.zip`.

## Git

- Workflow form `local-hub-source` (from `.hagicode/project.yaml`). Default branch `main`. `origin` is the local hub; `github` is the public host.
- Commit on `main` and push `origin`. `.gitea/workflows/sync-main.yml` then fast-forwards GitHub's `main` to the hub's `main`, on each push to `main` and every 30 minutes.
- Do not push to `github` directly and never force-push. The sync fails on a diverged GitHub `main` instead of overwriting it.

## Gotchas

- Large binary diffs: every update rewrites DLLs in git history, so the repo grows. Do not commit unrelated binaries or intermediate files into `Managed/`; the sync deletes anything that is not in the game folder.
- `rsync --delete` mirrors the source exactly, so files that are in `Managed/` but not in the source folder are removed.
- The `Managed.zip` asset is not what consumers download; they use the release's source zipball. Make sure the sync is committed before publishing a release.
