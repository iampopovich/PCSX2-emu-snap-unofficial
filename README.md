# PCSX2 Fresh (snap)

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/pcsx2-fresh)

Unofficial snap of [PCSX2](https://pcsx2.net), the open-source PlayStation 2
emulator. It repackages the `pcsx2-stable` Ubuntu 24.04 package from the PCSX2
team's PPA ([ppa:pcsx2-team/pcsx2-daily](https://launchpad.net/~pcsx2-team/+archive/ubuntu/pcsx2-daily))
together with `pcsx2-patches`, for amd64. Not affiliated with or endorsed by the
PCSX2 team.

    sudo snap install pcsx2-fresh
    sudo snap connect pcsx2-fresh:joystick          # gamepads
    sudo snap connect pcsx2-fresh:removable-media   # games on /media, /mnt
    sudo snap connect pcsx2-fresh:bluez             # optional, Bluetooth controllers
    sudo snap connect pcsx2-fresh:mount-observe     # optional

## Automatic updates

`.github/workflows/build-and-publish.yml` runs every day at 09:00 UTC, on
manual dispatch from the Actions tab, and on pushes to `main` that change
`snapcraft.yaml`, `command-chain/` or the workflow itself:

1. `check-upstream` reads the newest `pcsx2-stable` source published for noble
   in the PPA (Launchpad API) and compares it with the version in the `stable`
   channel of `pcsx2-fresh`.
2. If they differ (or the run was manual or a push), `build-and-publish` builds
   the snap for amd64 and uploads it to `edge`.
3. `promote-to-stable` promotes `edge` to `stable`.

The version is read from the package changelog at build time (`adopt-info`),
so new PPA releases need no commit here.

Required repository secret: `SNAPCRAFT_STORE_CREDENTIALS`
(`snapcraft export-login --snaps=pcsx2-fresh --channels=edge,stable creds.txt`).

## Notes

- Settings, memory cards, save states and caches live in
  `~/snap/pcsx2-fresh/common` (`.config/PCSX2`, `.local/share`, `.cache`), so
  they survive snap updates. A config left in the older
  `~/snap/pcsx2-fresh/current/.config/PCSX2` location is moved there on start.
- Games are reachable in `$HOME` (non-hidden paths) and, after connecting
  `removable-media`, in `/media` and `/mnt`.
- No BIOS, firmware or games are included. PCSX2 needs a BIOS dumped from your
  own PlayStation 2 console.
- PlayStation 2 and PS2 are registered trademarks of Sony Interactive
  Entertainment. This snap is not affiliated with Sony Interactive
  Entertainment.
- Bugs specific to this packaging belong in this repository's issue tracker,
  not upstream.

## License

Packaging files in this repository: GPL-3.0 (see `LICENSE`).
PCSX2 itself: GPL-3.0-or-later, Copyright the PCSX2 Dev Team.
