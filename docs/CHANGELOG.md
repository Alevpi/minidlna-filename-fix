# Changelog

This changelog records the downstream MiniDLNA builds and the tested behavior. Local package suffixes identify this project's build iterations; they are not Debian release versions.

## 1.3.3+dfsg-1.1+nas4 — verified on the HomeLab NAS

Build date: 2026-12-13
Base: Debian 13 (Trixie) source package 1.3.3+dfsg-1.1
Runtime: Debian 13 (Trixie), OpenMediaVault 8.8.4-1, openmediavault-minidlna 8.1
Architecture: amd64

- Built successfully with dpkg-buildpackage -us -uc -b.
- Retained the complete Debian Trixie patch series, including 16-Add-compatibility-with-FFMPEG-7.0.patch.
- Added Debian patch 19-upnpevents-unsubscribe-while-connecting.patch from the Debian 1.3.3+dfsg-2 source patch archive. This addresses the unsubscribe-during-initial-event-notification race that could leave notify->sub null before upnp_event_prepare() and trigger an assertion.
- Added local Quilt patch 23-video-title-use-filename.patch in upnpsoap.c. It applies the nas3 video filename behavior to the Trixie source: video dc:title, title sorting (including forced and LG client ordering), and title search use OBJECTS.NAME; non-video objects continue to use DETAILS.TITLE.
- Deliberately did not include the separate backports 18-CVE-2026-29508-dff-parser-bounds.patch or 22-dsf-parser-bounds.patch, as explicitly decided for this local deployment. This records the build composition; it is not a security recommendation.
- Installed over 1.3.3+dfsg-1.1+nas3. APT proposed only the minidlna package upgrade, with no package additions or removals.
- Verified the installed package version, preserved /etc/minidlna.conf checksum, retained the systemd mounts.conf drop-in and both disk mount dependencies.
- Service remained active during post-install observation; no recurrence of the reported UPnP assertion was observed in that check.
- Changed media_dir entries to point directly to the media directories Фильмы and Сериалы, rather than the UUID mount roots. This removed the UUID directory level from the DLNA tree. The library was re-indexed; files.db was retained and repopulated (approximately 12 MB after scanning).
- Windows Explorer DLNA view confirmed the desired layout: HomeLab NAS / Фильмы and HomeLab NAS / Сериалы.

The exact generated nas4 Quilt patch is specific to the Debian Trixie source context. The repository's 0001-video-title-use-filename.patch remains the published original nas3 diff; its hunk context did not apply cleanly to the Trixie source, so the five semantic edits were reapplied and verified before quilt refresh generated 23-video-title-use-filename.patch.

## 1.3.3+dfsg-1.1+nas3 — verified

- Changed the ContentDirectory response/query layer in upnpsoap.c.
- For video objects, expose the physical object name as the DLNA title; retain the database title for non-video objects.
- Apply the same video-title expression to dc:title sorting and title search.
- Keep music playlist sorting unchanged.
- Installed successfully on Debian 13 / OpenMediaVault 8.8.3-1.
- Verified on Samsung QE49Q6FNA: video names and ordering behaved as intended.

## 1.3.3+dfsg-1.1+nas2 — superseded, not a release

- Attempted to set the video title from the physical filename in GetVideoMetadata() in metadata.c.
- The database DETAILS.TITLE continued to contain embedded titles.
- This attempt did not solve the client-visible behavior and is not the recommended fix.

## 1.3.3+dfsg-1.1+nas1 — historical security-backport build base

- Debian Trixie source package base: 1.3.3+dfsg-1.1.
- Included the Debian security patches 18-CVE-2026-29508-dff-parser-bounds.patch and 22-dsf-parser-bounds.patch.
- These two patches are not part of nas4, by the explicit local deployment decision recorded above.

## Patch composition in nas4

The effective nas4 series was:

    01-run-instead-of-var-run.patch
    03-make-sure-the-database-is-closed-after-scanning.patch
    07-fix-multi-artist-album-handling.patch
    08-Fix-testupnpdescgen-build.patch
    10-do-not-close-socket-on-sighup.patch
    13-spelling-and-typos.patch
    14-autoupdate.patch
    15-thumbnails.patch
    16-Add-compatibility-with-FFMPEG-7.0.patch
    19-upnpevents-unsubscribe-while-connecting.patch
    23-video-title-use-filename.patch

The 18 and 22 patches were present in the downloaded Debian -2 patch archive but were not added to the series and were not applied.
