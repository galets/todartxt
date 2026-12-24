# BUILD

## deb package

```bash
dart pub global activate flutter_distributor
export PATH="$PATH:$HOME/.pub-cache/bin"

flutter_distributor release --name=stable --jobs=stable-linux-deb
find dist/ -name '*.deb'
```

## android release build (via flutter_distributor)

```bash
dart pub global activate flutter_distributor
export PATH="$PATH:$HOME/.pub-cache/bin"

flutter_distributor release --name=stable --jobs=stable-android-apk
find dist/ -name '*.apk'
```

## Creating a GitHub Release

The CI workflow (`.github/workflows/build.yml`) runs on every push to `master`: it runs `flutter test`, bumps the `+N` build number in `pubspec.yaml` (pushing a `chore: bump build number to <version> [skip ci]` commit back to `master`), builds the Linux `.deb` and Android `.apk` via `flutter_distributor`, and uploads them as the `dist` workflow artifact. It does **not** automatically create a GitHub Release.

Tags follow the `v<version>` format (e.g. `v1.3.2`).

1. **Bump the version name (if releasing a new version):** edit `version:` in `pubspec.yaml` (e.g. `1.3.2` → `1.4.0`), push to `master`, and wait for the `build` workflow to finish.
2. **Pull the CI build-number bump commit:**
   ```bash
   git pull
   ```
3. **Get the `.deb` and `.apk` artifacts:**
   - From the latest CI run:
     ```bash
     gh run download --name dist --dir dist
     ```
   - Or build them locally using the `flutter_distributor` commands above.
4. **Tag and create the release:**
   - Via `gh` CLI:
     ```bash
     VERSION=v1.3.2  # match the version name in pubspec.yaml
     git tag "$VERSION"
     git push origin "$VERSION"

     gh release create "$VERSION" \
       $(find dist/ -type f \( -name '*.deb' -o -name '*.apk' \)) \
       --title "$VERSION" \
       --generate-notes
     ```
   - Via the GitHub Web UI: go to **Releases → Draft a new release**, pick or create the `v<version>` tag on the latest `master` commit, click **Generate release notes**, attach the `.deb` and `.apk` files from the `dist` artifact, and click **Publish release**.
