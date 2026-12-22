# Seedr CloudStream: extension repository

CloudStream extension repository for **SeedrCloudStream**, an extension that plays your
personal [Seedr](https://www.seedr.cc) cloud library (movies and series) through the Seedr
Stremio addon. This repository only hosts the built extension. The source is private.

## Install

1. In CloudStream open **Settings → Extensions → Add repository**.
2. Enter:
   ```
   https://raw.githubusercontent.com/mecdeen/seedr-cloudstream-repo/main/repo.json
   ```
3. Open the repository and install **SeedrCloudStream**.
4. In **Settings → Extensions**, press the **⚙** icon next to SeedrCloudStream and paste your
   personal Seedr Stremio addon URL (`https://extend.seedr.cc/<your-token>/manifest.json`).
   The URL is checked against Seedr and stored encrypted on the device.

To install by hand, download the newest `SeedrCloudStream-vN.cs3` (or `SeedrCloudStream.cs3`,
which is always the latest), copy it to `/sdcard/Cloudstream3/plugins/`, and restart
CloudStream.

## Files

| File | Purpose |
|---|---|
| `repo.json` | Repository manifest, the URL you add in CloudStream |
| `plugins.json` | Plugin list: version, file hash, download URL |
| `SeedrCloudStream-vN.cs3` | Build of version N. Each version has its own file, so a cached plugin list never points at a file with a different hash |
| `SeedrCloudStream.cs3` | Copy of the latest build, for manual installs |

Files are published automatically by the private source repository's CI.
