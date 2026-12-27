# dde-daemon packaging source snapshot

This repository is **not** the upstream `dde-daemon` project.  It is the
build-ready source snapshot shared by the Gentoo DDE overlay and the Ubuntu
`ubuntu-deepinde` PPA.

## What is in here

- Upstream `dde-daemon` 6.3.2 source code.
- A complete Go `vendor/` tree, including `dde-api` 6.3.2, so the daemon
  builds offline.
- The patches from `dde-overlay` already applied:
  - `01-wallpaper-dirs-mkdir.patch`
  - `03-config-manager-optional.patch`
  - `04-timedate-missing-etc-timezone.patch`
  - `03-bluetooth-headset-input.patch` (WirePlumber bluez_input loopback source)
  - `0001-remove-gdk-pixbuf-xlib.patch` (applied to the vendored go-lib)

The upstream README is kept as `README.upstream.md` for reference only.
