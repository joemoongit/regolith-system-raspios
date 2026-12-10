# regolith-system-raspios

Metapackage for a complete Regolith system on Raspberry Pi OS (trixie, 64-bit), the counterpart of
`regolith-system-ubuntu` and `regolith-system-fedora`. Regolith's Debian trixie arm64 archive already
serves Raspberry Pi OS; this package adds what a Raspberry Pi OS Lite install lacks:

- a display manager (`lightdm`) and `xinit`;
- `gldriver-test`, Raspberry Pi's Xorg setup (display device selection and glamor check), which only
  Raspberry Pi's own desktop pulls in. Without it, Xorg on a Pi 4 or 5 sees two DRM devices (v3d and
  vc4), exits with `Cannot run in framebuffer mode`, and the screen stays black.

Tested on a Raspberry Pi 5 with Raspberry Pi OS Lite (64-bit, trixie, kernel 6.18.65+rpt-rpi-2712):
without this package, black screen and lightdm failed; with it, the LightDM greeter, keyboard login,
and Xorg on vc4 with glamor on V3D 7.1.

```
sudo apt install regolith-system-raspios regolith-session-flashback regolith-look-lascaille
```
