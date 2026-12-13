# Building the HomeLab MiniDLNA downstream package

This guide documents the verified nas4 build on Debian 13 (Trixie). It is a record of the source composition and build procedure, not a recommendation to omit security updates on other systems.

## Verified build

- Debian GNU/Linux 13 (Trixie)
- OpenMediaVault 8.8.4-1
- openmediavault-minidlna 8.1
- Source package: minidlna 1.3.3+dfsg-1.1
- Local package version: 1.3.3+dfsg-1.1+nas4
- Architecture: amd64
- FFmpeg 7 compatibility retained through Debian patch 16.

## 1. Obtain the Debian Trixie source package

Use the source package matching Debian 13/Trixie, not a binary from Debian Unstable. In the verified build, the official source files were downloaded from the Debian pool:

    minidlna_1.3.3+dfsg-1.1.dsc
    minidlna_1.3.3+dfsg.orig.tar.xz
    minidlna_1.3.3+dfsg-1.1.debian.tar.xz

Then extract and enter the source tree:

    dpkg-source -x minidlna_1.3.3+dfsg-1.1.dsc
    cd minidlna-1.3.3+dfsg

The .dsc inline signature could not be verified in the recorded build environment. dpkg-source successfully checked the source archive checksums declared in the .dsc and extracted/applied the Debian source patches. Do not describe this as a verified GPG signature.

## 2. Install/check build dependencies

On a matching Trixie build environment, install the package build dependencies and verify them before building:

    sudo apt update
    sudo apt build-dep minidlna
    dpkg-checkbuilddeps

The verified build had no unresolved build dependencies. The source package's debian/rules was not modified.

## 3. Preserve the Debian Trixie patch series

The standard Trixie series retained these patches, including FFmpeg 7 compatibility:

    01-run-instead-of-var-run.patch
    03-make-sure-the-database-is-closed-after-scanning.patch
    07-fix-multi-artist-album-handling.patch
    08-Fix-testupnpdescgen-build.patch
    10-do-not-close-socket-on-sighup.patch
    13-spelling-and-typos.patch
    14-autoupdate.patch
    15-thumbnails.patch
    16-Add-compatibility-with-FFMPEG-7.0.patch

## 4. Add the UPnP event race fix

The Debian 1.3.3+dfsg-2 patch archive was inspected. The following non-security fix was selected:

    19-upnpevents-unsubscribe-while-connecting.patch

It addresses the race where a subscriber is removed while the initial event notification is connecting. Without the guard, notify->sub can be null when upnp_event_prepare() reaches its assertion.

The following separate security patches were intentionally not included in this local nas4 build:

    18-CVE-2026-29508-dff-parser-bounds.patch
    22-dsf-parser-bounds.patch

They were not added to debian/patches/series and were not applied. This is a historical description of the user's local build decision, not a recommendation to run without applicable security fixes. For any new deployment, review Debian's current security advisories and supported package updates.

Add patch 19 to debian/patches and to debian/patches/series after the standard Trixie patches. Verify it applies with Quilt.

## 5. Add the physical video filename change

The original published patch is:

    patches/0001-video-title-use-filename.patch

That patch represents the successful nas3 behavior, but its original hunk context did not apply cleanly to the Trixie source. For nas4, the same five semantic changes were applied directly to the Trixie upnpsoap.c using Quilt, then exported as:

    23-video-title-use-filename.patch

The expression used for video titles and title operations is:

    CASE WHEN o.CLASS = 'item.videoItem' THEN o.NAME ELSE d.TITLE END

The change is applied to:
- dc:title sort criteria;
- the COLUMNS title expression returned by ContentDirectory queries;
- forced title sorting;
- LG client title ordering;
- title search criteria.

Non-video objects continue to use d.TITLE. The patch changes only upnpsoap.c. It does not rename media files or rewrite metadata.

For a fresh build, create a Quilt patch, add upnpsoap.c, make the equivalent five changes against the exact source version, refresh the patch, and inspect quilt diff. Do not assume the nas3 patch hunks apply unchanged to another Debian source revision.

The resulting nas4 patch series was:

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

## 6. Set the local package version and build

The verified changelog version was:

    1.3.3+dfsg-1.1+nas4

The changelog recorded the local build, UPnP unsubscribe race fix, physical video filename behavior, and retention of Debian Trixie patches/FFmpeg 7 compatibility.

Build binary packages:

    dpkg-buildpackage -us -uc -b

The recorded build completed successfully and produced the main minidlna package and its optional dbgsym package for amd64.

## 7. Install carefully

Before installing on a production NAS:
- verify the package version and architecture;
- simulate the APT transaction and confirm only intended packages change;
- preserve a copy of /etc/minidlna.conf;
- preserve local systemd drop-ins and verify mount dependencies remain intact.

The verified installation used APT to install the locally built minidlna .deb. It upgraded minidlna without adding or removing other packages. The /etc/minidlna.conf checksum remained unchanged, and the systemd mounts.conf drop-in remained present.

## 8. systemd media mount ordering

The tested NAS used this systemd drop-in:

    /etc/systemd/system/minidlna.service.d/mounts.conf

    [Unit]
    RequiresMountsFor=/srv/dev-disk-by-uuid-923612DC3612C0E1 /srv/dev-disk-by-uuid-1A96A5FF96A5DC0F

This ensures the media filesystems are mounted before MiniDLNA starts. Adapt the mount paths to the actual system. After changing a unit drop-in, run systemctl daemon-reload and verify the resulting Requires/After dependencies.

## 9. Configure clean DLNA library root names

To show the library names directly under the DLNA server rather than exposing UUID mount-point directory names, configure media_dir to point at the actual media folders:

    friendly_name=HomeLab NAS
    db_dir=/var/cache/minidlna
    media_dir=V,/path/to/Series
    media_dir=V,/path/to/Movies

On the tested system these paths ended in /Сериалы and /Фильмы on the two mounted NTFS volumes.

Changing media_dir roots changes the indexed paths and requires a library rescan/re-index. In the verified deployment the database was repopulated and was approximately 12 MB after scanning. Do not manually delete files.db or art_cache as a routine step. The service account must have read/traverse permission on the directories.

The confirmed Windows Explorer DLNA hierarchy was:

    This PC
    └── HomeLab NAS
        ├── Фильмы
        └── Сериалы

This does not change SMB share names or filesystem mount paths.

## 10. Validation checklist

After installation, validate on the actual DLNA clients:

1. The service is active and both media filesystems are mounted.
2. Video titles are the physical filenames, not embedded metadata titles.
3. Video title sorting and title search follow the physical filenames.
4. Music and other non-video titles still use metadata titles.
5. The UPnP assertion does not recur during real client use.
6. Windows/TV show the expected library roots.

The nas4 service was observed active after installation, and the previously reported UPnP assertion did not recur during the recorded post-install observation. Windows Explorer confirmed the simplified library root names. Do not generalize this limited observation into a guarantee for every client or workload.

## Notes

- This build guide records one tested configuration and is not a substitute for checking current Debian security updates.
- Do not use Debian Unstable binaries or repositories on a Trixie OMV system.
- Keep package source version, Debian patch series, and local Quilt patches under review when rebuilding.
- The filename change does not require deleting the MiniDLNA database. Changing media_dir roots does trigger re-indexing.
