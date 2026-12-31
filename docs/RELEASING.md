**English** · [Русский](ru/RELEASING.md)

# Releasing & Auto-Update

This guide is for the maintainer. It explains how to publish a release so users
get a stable, permanent download link that also powers the in-app updater.

## 1. Naming

Alter uses date-based versions in `YYYY.MM.DD` format. A release name can follow the date.

- **Tag:** `v2026.12.31`
- **Release title:** `Alter 2026.12.31`
- **APK asset name:** keep it **exactly** `app-release.apk` on every release, since the
  permanent link below depends on this name never changing.

## 2. Publish a release

1. Go to **Releases → Draft a new release**.
2. **Choose a tag** → type the new tag (e.g. `v2026.11.02`) → *Create new tag on
   publish*.
3. Set the **title** and paste your notes (use `.github/RELEASE_TEMPLATE.md`).
4. **Attach** the `app-release.apk` build as a binary asset.
5. Leave **"Set as the latest release"** checked.
6. **Publish release.**

> Binaries live in Releases, not in the repository tree. Do not commit the APK
> into the repo.

## 3. Permanent download link

Because the asset is always named `app-release.apk` and the release is marked latest,
this URL always resolves to the newest APK:

```
https://github.com/vanth34/Alter/releases/latest/download/app-release.apk
```

Use the permanent link on the website and Telegram. In `update.json`, use the APK URL for the specific tag so the file matches the release checksum.

## 4. In-app update check

Alter checks for updates by reading `update.json` from the `main` branch of this
repository:

```
https://raw.githubusercontent.com/vanth34/Alter/main/update.json
```

```json
{
  "versionCode": 2026123121,
  "versionName": "2026.12.31",
  "apkUrl": "https://github.com/vanth34/Alter/releases/download/v2026.12.31/app-release.apk",
  "sha256": "dae8441513ed022c30e556114c6f6aefa8e39f04c25619779d963e43f074d565",
  "changelog": ["New tool: Text converter", "New tool: Compare texts"]
}
```

- `versionCode`: if it is higher than the installed one, Alter shows the update
  dialog (Download, Later, Skip).
- `versionName` and `changelog`: shown in the dialog.
- `apkUrl`: where the APK is downloaded from.
- `sha256`: lower-case checksum of `app-release.apk`. When filled in, Alter verifies the
  download before installing; when empty, the check is skipped.

Update `update.json` **last**, after the release with `app-release.apk` is published,
otherwise users get a broken download link.

> Get the checksum with `sha256sum app-release.apk` on Linux/macOS or
> `(Get-FileHash app-release.apk).Hash.ToLower()` in PowerShell.
