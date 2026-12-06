# MiniDLNA physical video filename fix

A small downstream patch for MiniDLNA/ReadyMedia intended to make DLNA video items use their **physical filename** as the displayed title, rather than an embedded metadata title, and to apply the same rule to title sorting and title search.

The behaviour described here was tested in a home NAS setup with a Samsung QE49Q6FNA television. This is an independent community project, not an official MiniDLNA/ReadyMedia, OpenMediaVault, Debian, or Samsung project.

## Status

- [x] Working behaviour verified on a Samsung QE49Q6FNA client.
- [x] Built and installed on Debian 13 (Trixie) with OpenMediaVault 8.8.3-1.
- [x] MiniDLNA package version used for the successful test: `1.3.3+dfsg-1.1+nas3`.
- [x] Exact downstream source diff published: [0001-video-title-use-filename.patch](patches/0001-video-title-use-filename.patch).
- [ ] Clean-build instructions and validation steps will be added separately.

The published patch is the exact diff extracted by comparing the tested `upnpsoap.c` with the pristine upstream source archive for MiniDLNA `1.3.3+dfsg`. It contains only the successful `nas3` ContentDirectory change; it does not include the superseded `nas2` attempt or Debian security patches.

## What the downstream change does

The `upnpsoap.c` patch changes the ContentDirectory response/query layer:

- For video objects (`item.videoItem`), the DLNA title is taken from the physical object name (`OBJECTS.NAME`).
- For non-video objects, the existing database title (`DETAILS.TITLE`) remains in use.
- The same video filename expression is used for `dc:title` sorting and title search, so the displayed title and title ordering are consistent.
- Music playlist sorting remains unchanged.

This is deliberately a response-layer change. The embedded metadata stored in the MiniDLNA database is not rewritten, and a database rebuild is not required for this fix.

## Tested environment

| Component | Tested value |
|---|---|
| OS | Debian GNU/Linux 13 (Trixie) |
| OpenMediaVault | 8.8.3-1 |
| MiniDLNA source/package base | 1.3.3+dfsg-1.1 |
| Downstream package build | 1.3.3+dfsg-1.1+nas3 |
| Client | Samsung QE49Q6FNA |
| Result | Video titles shown using physical filenames; title sorting follows those names |

This is a report of one tested configuration, not a guarantee for every television, renderer, MiniDLNA version, or media format.

## Security patch provenance

The tested Trixie package also included Debian security fixes backported from Debian's newer source package to the Trixie source package:

- `18-CVE-2026-29508-dff-parser-bounds.patch`
- `22-dsf-parser-bounds.patch`

These security patches are separate from the local `nas3` filename/title change and are not included in the published filename patch. Do not treat the downstream filename fix as a substitute for installing supported security updates.

## OpenMediaVault configuration notes

The tested setup used the OpenMediaVault MiniDLNA plugin (version 8.1) to manage the service. Multiple video library roots were configured with separate `media_dir=V,...` entries. The MiniDLNA root container was set to `B` (Browse) so the television displayed the configured top-level library folders directly.

Example only — replace these paths with your own mounted media directories:

```ini
media_dir=V,/path/to/Movies
media_dir=V,/path/to/Series
```

Do not copy example paths blindly. Ensure the MiniDLNA service account has read/traverse permission on the selected media directories.

## Build and installation

The repository currently publishes the exact source patch. A complete reproducible Debian package build guide, including the separate Debian security backports used in the tested NAS package, has not yet been published.

The tested package was installed with Debian's normal package tooling. No Debian Unstable binary package or Unstable APT repository was used; the package was built against the Debian 13 runtime libraries.

## Safety and scope

- The change affects how video titles are exposed through DLNA; it does not rename or modify media files.
- It does not rewrite embedded metadata.
- It does not require deleting the MiniDLNA database.
- Review the patch against the exact MiniDLNA source version you build.

## Disclaimer

Provided as-is, without warranty. MiniDLNA/ReadyMedia, OpenMediaVault, Debian, and Samsung are trademarks or projects of their respective owners. This repository is not affiliated with or endorsed by them.
