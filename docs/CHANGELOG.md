# Changelog

This changelog records the downstream build iterations used during development. It is not a substitute for the source patches; exact patch files will be added only after they are exported from the tested source tree.

## 1.3.3+dfsg-1.1+nas3 — verified

- Changed the ContentDirectory response/query layer in `upnpsoap.c`.
- For video objects, expose the physical object name as the DLNA title; retain the database title for non-video objects.
- Apply the same video-title expression to `dc:title` sorting and title search.
- Keep music playlist sorting unchanged.
- Installed successfully on Debian 13 / OpenMediaVault 8.8.3-1.
- Verified on Samsung QE49Q6FNA: video names and ordering behaved as intended.

## 1.3.3+dfsg-1.1+nas2 — superseded, not a release

- Attempted to set the video title from the physical filename in `GetVideoMetadata()` in `metadata.c`.
- The database `DETAILS.TITLE` continued to contain embedded titles.
- This attempt did not solve the client-visible behaviour and is not the recommended fix.

## 1.3.3+dfsg-1.1+nas1 — security-backport build base

- Debian Trixie source package base: `1.3.3+dfsg-1.1`.
- Included the Debian security patches `18-CVE-2026-29508-dff-parser-bounds.patch` and `22-dsf-parser-bounds.patch`, backported from Debian's newer source package.
- Built against Debian 13 libraries; no Unstable binary package or Unstable APT repository was used.

## Publication notes

The repository will contain only the exact, reviewable source diff for the successful `nas3` behaviour and the applicable Debian security patches with their original attribution. Failed intermediate source edits will not be published as installable patches.
