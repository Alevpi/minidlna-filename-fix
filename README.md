# MiniDLNA physical video filename fix

A small downstream patch set for MiniDLNA/ReadyMedia intended to make DLNA video items use their **physical filename** as the displayed title, rather than an embedded metadata title, and to apply the same rule to title sorting and title search.

The behaviour described here was tested in a home NAS setup with a Samsung QE49Q6FNA television. This is an independent community project, not an official MiniDLNA/ReadyMedia, OpenMediaVault, Debian, or Samsung project.

## Status

- [x] Working behaviour verified on a Samsung QE49Q6FNA client.
- [x] Built and installed on Debian 13 (Trixie) with OpenMediaVault 8.8.3-1.
- [x] MiniDLNA package version used for the successful test: `1.3.3+dfsg-1.1+nas3`.
- [ ] Exact downstream source diff and reproducible patch files are being prepared for publication.
- [ ] Clean-build instructions and validation steps will be added alongside the patch files.

**Important:** this repository is being populated from a tested installation. Until the patch files are committed, this README is documentation of the observed result, not a ready-to-apply patch release.

## What the downstream change does

The successful `nas3` build changes the ContentDirectory response/query layer in `upnpsoap.c`:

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

These security patches are separate from the local `nas3` filename/title change. Their original Debian patch headers and copyright notices must be retained when they are added to this repository. Do not treat the downstream filename fix as a substitute for installing supported security updates.

## OpenMediaVault configuration notes

The tested setup used the OpenMediaVault MiniDLNA plugin (version 8.1) to manage the service. Multiple video library roots were configured with separate `media_dir=V,...` entries. The MiniDLNA root container was set to `B` (Browse) so the television displayed the configured top-level library folders directly.

Example only — replace these paths with your own mounted media directories:

```ini
media_dir=V,/path/to/Movies
media_dir=V,/path/to/Series
```

Do not copy example paths blindly. Ensure the MiniDLNA service account has read/traverse permission on the selected media directories.

## Build and installation

Exact reproducible build instructions will be committed with the source patch files after the final source diff and Debian packaging changes have been captured from the tested build tree. Do not attempt to reconstruct the patch from this README.

The tested package was installed with Debian's normal package tooling. No Debian Unstable binary package or Unstable APT repository was used; the package was built against the Debian 13 runtime libraries.

## Safety and scope

- The change affects how video titles are exposed through DLNA; it does not rename or modify media files.
- It does not rewrite embedded metadata.
- It does not require deleting the MiniDLNA database.
- Keep backups of your package configuration and build environment before experimenting.
- Review every patch against the exact MiniDLNA source version you build.

## Disclaimer

Provided as-is, without warranty. MiniDLNA/ReadyMedia, OpenMediaVault, Debian, and Samsung are trademarks or projects of their respective owners. This repository is not affiliated with or endorsed by them.
