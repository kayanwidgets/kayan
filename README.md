<div dir="rtl">

**بالعربي:** المستودع ده هو المكان اللي بينزل فيه ملف البرنامج (كيان)، وجواه ملف صغير اسمه `version.json` البرنامج بيقراه عشان يعرف فيه نسخة أحدث ولا لأ. لينك التحميل اللي بياخده الناس ثابت وما بيتغيرش:

https://github.com/kayanwidgets/kayan/releases/latest/download/kayan.apk

</div>

---

# kayan

Release host for the Kayan Android app (package `com.arabicwidgetpro`).

This repository holds the APK releases and the small version file that installed copies read to find updates.

## Stable URLs

- Latest APK: `https://github.com/kayanwidgets/kayan/releases/latest/download/kayan.apk`
- Version file: `https://raw.githubusercontent.com/kayanwidgets/kayan/main/version.json`

Both addresses stay the same from version to version. The APK URL is GitHub's "latest release" redirect, so it always serves the asset named `kayan.apk` on the newest published release. The version file is a commit on `main`.

## Publishing a release

1. Create a release tagged `v<versionName>`, for example `v1.4.1`. Upload the APK as an asset named exactly `kayan.apk`. Publish it (not a draft, not a pre-release) so it becomes the latest release.
2. Update `version.json` on `main` so it matches the release.
3. Nothing else. Installed copies poll `version.json` and compare its `versionCode` with their own.

## version.json format

```json
{
  "versionCode": 27,
  "versionName": "1.4.0",
  "apkUrl": "https://github.com/kayanwidgets/kayan/releases/latest/download/kayan.apk",
  "minSupportedVersionCode": 27,
  "sha256": "1e0e9e023e34a71d6136e270ddeb5b12c57da66c7601d650f688efb842ebe88d",
  "sizeBytes": 126270504,
  "publishedAt": "2026-12-16T00:00:00Z",
  "notes": ""
}
```

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `versionCode` | integer | yes | The APK's `android:versionCode`. The app offers an update only when this is greater than its own installed `versionCode`. |
| `versionName` | string | yes | Display name of the version, for example `1.4.1`. Shown to the user. |
| `apkUrl` | string | yes | Absolute `https` URL of the APK file. Normally the stable latest-APK URL above. |
| `minSupportedVersionCode` | integer | no | Installs below this are no longer supported; the app tells the user to install manually. `0` or missing means no minimum. |
| `sha256` | string | no | Hex SHA-256 of the APK, checked before installing. |
| `sizeBytes` | integer | no | Expected APK size in bytes. |
| `publishedAt` | string | no | ISO 8601 UTC timestamp of the release. |
| `notes` | string | no | Short release note shown to the user. Arabic is fine. |

Rules:

- Clients must ignore unknown fields, so the format can grow without breaking older installs.
- `versionCode` is the only field that decides whether an update exists. `versionName` is never compared.
- Keep `minSupportedVersionCode` at or below the oldest build still in use.

## Alternative without a version file

`GET https://api.github.com/repos/kayanwidgets/kayan/releases/latest` returns the latest release as JSON: `tag_name`, `published_at`, `body`, and `assets[].browser_download_url` plus `assets[].size`. Unauthenticated requests are limited to 60 per hour per IP, so an app should not poll it more than a few times a day. The `version.json` file above is the primary path because it carries `versionCode` and a checksum.
