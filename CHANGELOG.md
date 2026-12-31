# Changelog

Changes in this fork relative to upstream [d3vilh/openvpn-server](https://github.com/d3vilh/openvpn-server) `0.5.5`.
The format follows [Keep a Changelog](https://keepachangelog.com/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.1] - 2026-12-31

### Changed
- **Images are published** to GitHub Container Registry: `ghcr.io/dubey-omprakash/openvpn-server` and `ghcr.io/dubey-omprakash/openvpn-ui`.
  A fresh server needs only `git clone`, two files to edit and `docker compose up -d`; nothing has to be built locally.
- The compose files take versions, the admin login and the VPN ranges from a `.env` file (`.env.example` is included, `.env` is ignored by git).
- **No default web-interface password any more.** `docker compose up` stops with a message if `OPENVPN_ADMIN_PASSWORD` or
  `OPENVPN_UI_SECRET_KEY` is empty. The UI version in the compose files is now 1.3.4.
- `config/easy-rsa.vars` and `server.conf` carry neutral example values (India) and comments saying what to change before the first start.
- The README is rewritten for this project: values to set before installing, install, first steps, upgrade, backup, certificate rules,
  troubleshooting. The long upstream text and its links to other projects were removed.
- `build-image.sh` also tags `ghcr.io/dubey-omprakash/openvpn-server:<version>`.
- `validate-server.sh` also checks `.env.example`, the `.env` ignore rule, the required admin password and that no upstream image or default password is referenced.

### Added
- `.github/workflows/publish.yml`: builds and publishes the image when a version tag is pushed, or by hand from the Actions tab.
  It refuses to publish when the version does not match the `LABEL version` of the Dockerfile.

## [1.0.0] - 2026-12-01

### Changed
- Base image pinned to `alpine:3.24` (was the moving `alpine` tag).
- OpenVPN is installed from the 2.7 series (`openvpn~=2.7`); the image carried 2.6.x before.
- `build-image.sh` reads the version from the `Dockerfile` and tags `local/openvpn-server:<version>` and `latest`.
- The compose files use the locally built `local/openvpn-server` and `local/openvpn-ui` images.
- Image labels updated (maintainer, source, description).

### Added
- `validate-server.sh` (script syntax, pins, version consistency, compose files).
- `NOTICE`, `.gitattributes`.

### Removed
- Upstream funding configuration (`.github/FUNDING.yml`).

### Notes
- `build-image.sh` prints the Alpine, OpenVPN, OpenSSL and EasyRSA versions after the build.
- OpenVPN 2.7 no longer compresses outgoing data and rejects some long-deprecated options; the default `server.conf`
  of this repository uses none of them. Check `docker logs openvpn` for warnings after the first start.
- Not changed in this release: `bin/oath.sh` (2FA) and the EasyRSA scripts.
