# MegaHub-DP

Encrypted data packs (OBB files) for **MegaHub-Android**, the Android karaoke app. This repository holds the pack builder tools, the content source folders and the pack manifests. Each pack is published as its own GitHub release, and the app downloads them from links built into the app.

> **Transparency note:** This project was vibe coded. It was built by working with AI coding tools, guided by a human.

## Packs

| Pack | File | Contents | Needed |
|---|---|---|---|
| Songs | `defaultSongs.obb` | MIDI karaoke songs and `defaultSongs.db` | Optional |
| Musics | `defaultMusics.obb` | MP3 songs and `defaultMusics.db` | Optional |
| MVs | `defaultMVs.obb` | Music videos and `defaultMVs.db` | Optional |
| BGVs | `defaultBGVs.obb` | Background videos | Always required |

The default SoundFont, fonts, the encrypted score cue and the typing sound stay inside the app APK, not in the packs.

## Encryption

Every pack is always built encrypted. There is no plain-text option.

- Each entry's data is encrypted with AES-256-CTR and split into 64 KiB pages, each with a 16-byte HMAC-SHA256 tag. A video can still seek into any page, and a damaged page is refused instead of played.
- The entry index is encrypted too, so song titles and file names do not show up in `strings` on the file.
- The 128-byte header carries `MHUB`, the format version, pack kind, `versionCode`, entry count, chunk size, wrap mode, salt, the AES-KW wrapped content key, the stored index length and a SHA-256 of the whole file (with the digest field zeroed).
- The content key is wrapped with a key derived from the owner's password with PBKDF2-HMAC-SHA256 (200,000 rounds, fixed salt). The app never holds the password; it holds only the derived wrap-key material as split fragments in `PackKeyMaterial.kt`.
- This protects against casual copying (unzip, dragging files out, sharing). It is not DRM and does not stop a determined reverse-engineer.

## Release layout

Each built pack goes into its own release folder with its own one-pack `manifest.json`:

```
releases/
  Songs/
    defaultSongs.obb
    manifest.json
  BGVs/
    defaultBGVs.obb
    manifest.json
```

Upload both files from a pack's folder to that pack's release (for example one release for Songs and one for BGVs).

Each `manifest.json` lists only its own pack:

```json
{
  "version": 1,
  "packs": [
    {
      "kind": "Songs",
      "file": "defaultSongs.obb",
      "folder": "Songs",
      "version": 1,
      "size": 33054,
      "sha256": "0179794389bb753ee0aad0f213d2556ccd4ca3de821a1fcee21ffee7baecaedf",
      "url": "defaultSongs.obb"
    }
  ]
}
```

The app checks the file size and SHA-256, opens the pack once to check its kind and version, and only then moves it into place. A failed download never replaces a working pack.

## Building packs

Requirements: Python 3, Java 17, and content folders under `assets/obb/`:

- `defaultSongs/` (MIDI files)
- `defaultMusics/` (MP3 files)
- `defaultMVs/` (video files)
- `defaultBGVs/` (background videos)

Run this in **cmd**:

```cmd
cd /d C:\Apktool\MegaHub-DP
set "MEGAHUB_OBB_PASSWORD=YOUR_PASSWORD_HERE"
python tools\build_obb_packs.py
```

- The password is read only from the `MEGAHUB_OBB_PASSWORD` environment variable. It is never printed, logged, written to a file or committed. `set` applies to that cmd window only. If the password contains `%`, type it as `%%`.
- The builder reads the `default<Kind>` folders and skips a pack whose folder has no files, so Musics and MVs can be added in a later build. BGVs fails when its folder is empty.
- Output goes to `build/obb/com.rjayon.megahub/releases/<Kind>/` as the `.obb` file and its `manifest.json`.
- Each build also rewrites `PackKeyMaterial.kt` and the encrypted score cue (`score_cue.dat`) in the MegaHub-Android project from the same password. Rebuild and reinstall the app after a pack build; old packs built with another password will no longer open.

## Current state

- The packs in the old `v0.1.0-test.1` release were small test assets only (10 songs per song pack).
- Real content is ready for **Songs** (`defaultSongs`) and **BGVs** (`defaultBGVs`).
- **Musics** and **MVs** content folders are still being prepared.

## Related

- **MegaHub-Android** — the Android karaoke app that downloads and reads these packs.
- **MegaHub-PC** — desktop app in Rust (future plans).
- **MegaHub-Main** — hardware-box build like MegaVision, not an app (future plans).

## Note

MegaHub is a personal project. All rights reserved.
