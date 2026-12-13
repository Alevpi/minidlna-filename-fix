# MiniDLNA physical video filename fix

A downstream MiniDLNA/ReadyMedia customization for OpenMediaVault that exposes the **physical filename** of video files as their DLNA title, while preserving metadata titles for music and other non-video objects.

The work was developed and tested on a Debian 13 (Trixie) / OpenMediaVault NAS. This is an independent community project, not an official MiniDLNA/ReadyMedia, OpenMediaVault, Debian, or Samsung project.

## Current verified build

- [x] Local package 1.3.3+dfsg-1.1+nas4 built from Debian Trixie source package 1.3.3+dfsg-1.1.
- [x] Built and installed on Debian 13 (Trixie), OpenMediaVault 8.8.4-1.
- [x] OpenMediaVault MiniDLNA plugin 8.1.
- [x] FFmpeg 7 compatibility retained through Debian Trixie's 16-Add-compatibility-with-FFMPEG-7.0.patch.
- [x] Video filename behavior retained from nas3, adapted as Quilt patch 23-video-title-use-filename.patch against the Trixie source.
- [x] Added Debian's 19-upnpevents-unsubscribe-while-connecting.patch to fix the UPnP unsubscribe/initial-notification race that caused an assertion in upnp_event_prepare().
- [x] The two additional security backports 18-CVE-2026-29508-dff-parser-bounds.patch and 22-dsf-parser-bounds.patch were deliberately not included in this local build. This is a build-specific choice, not a recommendation to skip Debian security updates.
- [x] Installed package verified running; no repeat of the reported UPnP assertion during the post-upgrade observation.
- [x] DLNA library roots configured as the actual media folders (Фильмы and Сериалы) rather than disk mount-point roots, so UUID-based mount directory names are not shown as an intermediate level in the DLNA tree.
- [x] Windows DLNA view confirmed the desired top-level layout: HomeLab NAS / Фильмы and HomeLab NAS / Сериалы.

The published 0001-video-title-use-filename.patch documents the original nas3 ContentDirectory change. It is not the exact Quilt patch file generated for the Trixie nas4 source: the original patch's hunk context did not apply cleanly to that source tree. The Trixie build used a separately generated 23-video-title-use-filename.patch after the same five semantic changes were applied and verified.

## What the filename change does

The upnpsoap.c ContentDirectory/query-layer change uses the following SQL expression for video titles and corresponding title operations:

    CASE WHEN o.CLASS = 'item.videoItem' THEN o.NAME ELSE d.TITLE END

- Video items expose the physical object name (OBJECTS.NAME) as dc:title.
- Non-video items retain the database metadata title (DETAILS.TITLE).
- The same expression is used for title sorting, including forced/LG client ordering, and title search.
- Music metadata and playlist sorting are not intentionally changed.

This is a response/query-layer change. It does not rename media files or rewrite embedded metadata. The filename patch by itself does not require deleting or rebuilding files.db.

## DLNA library layout

MiniDLNA media_dir entries should point to the desired visible library folders, not to the disk mount roots, when mount-point directory names should be hidden from the DLNA hierarchy.

Example:

    friendly_name=HomeLab NAS
    media_dir=V,/path/to/Movies
    media_dir=V,/path/to/Series

On the tested NAS, the entries point directly to the Фильмы and Сериалы directories below their respective UUID mount points. The resulting Windows DLNA view is:

    This PC
    └── HomeLab NAS
        ├── Фильмы
        └── Сериалы

Changing media_dir roots changes the indexed library paths and triggers a rescan/re-index. Keep the existing database directory; do not manually delete files.db or art_cache. Ensure the service account can read/traverse the selected directories. This affects DLNA presentation only; it does not change mount points or SMB share paths.

## Build baseline and patch series

The nas4 package was built from the official Debian Trixie source package minidlna 1.3.3+dfsg-1.1, retaining the Debian patch series including FFmpeg 7 compatibility. It additionally applied Debian patch 19-upnpevents-unsubscribe-while-connecting.patch and the local video-title patch 23-video-title-use-filename.patch.

The local build did not include Debian's separate patches 18-CVE-2026-29508-dff-parser-bounds.patch and 22-dsf-parser-bounds.patch, by explicit local deployment decision. Do not interpret this as a statement that security updates are unnecessary. Use supported Debian updates and review the current security status of the source package before reproducing this build elsewhere.

See the Build guide and Changelog for the exact build notes.

## Tested environment

| Component | Verified value |
|---|---|
| OS | Debian GNU/Linux 13 (Trixie) |
| OpenMediaVault | 8.8.4-1 |
| OMV MiniDLNA plugin | 8.1 |
| Debian source base | 1.3.3+dfsg-1.1 |
| Local package | 1.3.3+dfsg-1.1+nas4 |
| FFmpeg compatibility | Debian Trixie FFmpeg 7 patch retained |
| DLNA filename behavior | Video titles use physical filenames |
| DLNA folder layout | Фильмы and Сериалы directly under HomeLab NAS |
| Client verification | Windows Explorer DLNA view |

This records one tested home NAS configuration, not a guarantee for every renderer, television, media format, or MiniDLNA release.

## Safety and scope

- The filename change affects DLNA responses, not the underlying media files.
- Embedded metadata is not rewritten.
- Do not remove the MiniDLNA database as a routine part of applying the filename patch.
- Changing media_dir roots does require the library to be re-indexed.
- Keep the OMV-managed configuration and systemd mount dependencies intact when adapting this setup.
- Review Debian's current security updates independently of these local patches.

## Disclaimer

Provided as-is, without warranty. MiniDLNA/ReadyMedia, OpenMediaVault, Debian, and Samsung are trademarks or projects of their respective owners. This repository is not affiliated with or endorsed by them.
