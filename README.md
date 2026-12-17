# dde-daemon packaging source snapshot

This repository is **not** the upstream `dde-daemon` project.  It is the
build-ready source snapshot shared by the Gentoo DDE overlay and the Ubuntu
`ubuntu-deepinde` PPA.

## What is in here

- Upstream `dde-daemon` 6.3.1 source code.
- A complete Go `vendor/` tree, including `dde-api` 6.3.1, so the daemon
  builds offline.
- The patches from `dde-overlay` already applied:
  - `01-wallpaper-dirs-mkdir.patch`
  - `03-config-manager-optional.patch`
  - `04-timedate-missing-etc-timezone.patch`
  - `0001-remove-gdk-pixbuf-xlib.patch` (applied to the vendored go-lib)

The upstream README is kept as `README.upstream.md` for reference only.

## Why this repository exists

`dde-daemon` 6.3.1 imports new `dde-api` packages but its released `go.mod`
still pins an older pseudo-version.  The daemon also needs the overlay's
wallpaper and ConfigManager fixes.  Gentoo and Ubuntu must build exactly the
same tree, so the vendored, patched snapshot is kept here.

## Where the pieces live

| Piece | Location |
|---|---|
| Upstream project | https://github.com/linuxdeepin/dde-daemon |
| Patch source of truth | https://github.com/Gentoo-deepinDE/dde-overlay (`dde-base/dde-daemon/files/`) |
| Ubuntu packaging | https://github.com/Gentoo-deepinDE/ubuntu-dde (`packages/dde-daemon/`) |
| This snapshot | tag `6.3.1` of this repository |

## Building

```bash
export GO111MODULE=on
export GOFLAGS=-mod=vendor
export GOPROXY=off
go build ./...
```

The `replace github.com/linuxdeepin/dde-api => ../dde-api` line mirrors the
overlay; with `-mod=vendor` the replacement is already present under
`vendor/` and no sibling checkout is needed.

## Acknowledgements

Upstream `dde-daemon` is developed by Deepin / UnionTech and contributors:
https://github.com/linuxdeepin/dde-daemon

The patch set and build decisions come from the Gentoo DDE community:
https://github.com/Gentoo-deepinDE/dde-overlay
