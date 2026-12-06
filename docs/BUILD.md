# Building with the physical video filename patch

This guide applies the downstream filename patch to a Debian source package and builds a native Debian package. It does not publish or install a prebuilt NAS binary.

## Scope and tested baseline

The filename patch was extracted from the tested MiniDLNA `1.3.3+dfsg` source tree and verified on:

- Debian GNU/Linux 13 (Trixie)
- OpenMediaVault 8.8.3-1
- MiniDLNA package `1.3.3+dfsg-1.1+nas3`
- Samsung QE49Q6FNA

The successful NAS package also contained two separate Debian security backports:

- `18-CVE-2026-29508-dff-parser-bounds.patch`
- `22-dsf-parser-bounds.patch`

Those security patches are **not** part of `0001-video-title-use-filename.patch`. A build that omits applicable security fixes is not equivalent to the tested NAS package. Use a currently supported Debian source package with its security fixes, and verify the source patch series before building. Do not fetch or mix binaries from Debian Unstable.

## 1. Prepare a Debian build environment

Use Debian 13/Trixie and repositories matching that release. Ensure matching `deb-src` entries are enabled; then:

```sh
sudo apt update
sudo apt install build-essential devscripts quilt dpkg-dev
sudo apt build-dep minidlna
apt source minidlna
```

If `apt source` reports that no source URI is configured, enable the matching Trixie `deb-src` entries in your APT sources, run `sudo apt update`, and retry. Do not add Debian Unstable repositories.

## 2. Check the source package before changing it

Enter the extracted source directory:

```sh
cd minidlna-*/
```

Inspect the source version and Debian patch series:

```sh
dpkg-parsechangelog -S Version
cat debian/patches/series
```

Confirm that the source is the intended MiniDLNA version and that all security fixes applicable to your Debian release are present. In particular, the tested NAS build included the two security backports listed above. If you cannot establish that the source package contains the required security fixes, stop and resolve that first; do not treat this filename patch as a security update.

## 3. Add the filename patch using Quilt

Download or copy `patches/0001-video-title-use-filename.patch` from this repository into a location accessible from the source tree. For example, if you saved it in `/tmp`:

```sh
quilt new 23-video-title-use-filename.patch
quilt add upnpsoap.c
patch -p1 < /tmp/0001-video-title-use-filename.patch
quilt refresh
```

Quilt records the new patch in `debian/patches/series`. Check the result:

```sh
tail -n 5 debian/patches/series
quilt applied
```

The patch changes only `upnpsoap.c`. It changes the ContentDirectory title expression for video objects to use `OBJECTS.NAME`, while retaining `DETAILS.TITLE` for non-video objects. It also applies that expression to title sorting and title search.

## 4. Set a distinct local package version

The package version must be newer than the installed package if you intend to upgrade it. Choose a local version suffix appropriate to the source version you downloaded. For the exact tested Debian revision, an example is:

```sh
dch --newversion '1.3.3+dfsg-1.1+nasfix1' --distribution trixie 'Use physical filenames for DLNA video titles, sorting and search.'
```

If your source package has a different upstream or Debian revision, adapt the version accordingly rather than copying the example unchanged. Do not reuse the tested `nas3` version for a different build.

## 5. Build the binary package

From the source root:

```sh
dpkg-buildpackage -us -uc -b
```

The resulting `.deb` files are written to the parent directory. Review the build log and package version before installing anything.

## 6. Install and validate

Install only the main `minidlna` package built for your own Debian release and architecture (not the optional `minidlna-dbgsym` package). Use APT so dependencies are resolved:

```sh
sudo apt install ../minidlna_<your-built-version>_amd64.deb
sudo systemctl status minidlna --no-pager
```

Replace the example package filename with the exact file produced by your build. Review APT's proposed changes before confirming.

Then test from the DLNA client:

1. Video titles should match the physical filenames, not embedded metadata titles.
2. Title ordering should follow those filenames.
3. Non-video titles should retain their existing metadata-based behaviour.
4. Existing media files and the MiniDLNA database should remain unchanged.

This is a ContentDirectory response/query-layer change. It does not rename media, rewrite embedded metadata, or require deleting/rebuilding `files.db`.

## Notes

- Review the Debian changelog and patch series before every build; package versions and security fixes change over time.
- Do not use Debian Unstable binaries or repositories on a Trixie system.
- This guide is for building from source. It is not a recommendation to install an unreviewed package on a production NAS.
- The patch was tested on one Samsung television and one OMV/Debian setup; compatibility with other renderers is not guaranteed.
