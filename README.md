# indigo-packages

The `[indigo]` pacman repository for Indigo, Mike's Arch-based distribution.
This repository holds no source: only built, signed packages, as assets of the
[`x86_64`](https://github.com/mk6502/indigo-packages/releases/tag/x86_64) (PCs) and
[`aarch64`](https://github.com/mk6502/indigo-packages/releases/tag/aarch64) (Apple silicon
Macs) releases.
They are built and uploaded by `distro/scripts/publish.sh` in the (private)
os-desktop repository.

```ini
[indigo]
SigLevel = Required DatabaseRequired
Server = https://github.com/mk6502/indigo-packages/releases/download/$arch
```

Packages are signed with the key `0EF66C555E637616AA42C163F2D8AFF1F119BA06`
("Indigo Package Signing"), which the `indigo-keyring` package installs.
Trust it once before the first install:

```sh
sudo pacman-key --add indigo.gpg
sudo pacman-key --lsign-key 0EF66C555E637616AA42C163F2D8AFF1F119BA06
```
