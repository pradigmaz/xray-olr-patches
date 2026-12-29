# xray-olr-patches — OLR 3.2 Patch Delivery Rules

- **Purpose**: Player-facing hotfix/patch delivery repository for OLR 3.2 (`patch_manifest.json`, `patch_version.ini`, `news.json`, GitHub Releases). Source code lives in `../XRAY-OLR-DEV-SOURCE-X64`.
- **Zero-404 Release Order**: Upload the release archive (`OLR_3.2.x.y_Hotfix.7z`) via `gh release create v3.2.x.y ...` **before** committing and pushing updated `patch_manifest.json`, `patch_version.ini`, and `news.json`.
- **Revision Policy**: Every new version (`3.2.x.y`) starts at `revision = 1`. Increment `revision` only when re-uploading a fix under the same version tag.
- **Remotes (DO NOT MIX)**:
  - `origin` (`https://github.com/pradigmaz/xray-olr-patches.git`): active release channel on branch `main`.
  - `gitverse` (`https://gitverse.ru/Zaikana/xray-olr-patches.git`): remote `refs/heads/main` tracks the diverged RU-only branch `gitverse-ru` (rewritten `gitverse.ru` URLs, frozen at `3.2.1.1`). **NEVER** run `git push gitverse main`. Only update `gitverse` when explicitly requested, after uploading the release archive to GitVerse, via `git push gitverse gitverse-ru:main` (or explicit `--force` if converting to a direct GitHub mirror).
- **Pre-Release Cross-Check**: Before tagging `v3.2.x.y`, confirm `gamedata/scripts/olr.script` (`modver`) was bumped to `3.2.x.y` **prior** to running `build_engine.cmd release_x64` so the in-game main menu matches the manifest version.
