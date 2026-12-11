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
sudo regolith-raspios-session x11      # Raspberry Pi OS with desktop only
```

On the image with desktop, `/etc/lightdm/lightdm.conf` names the Raspberry Pi desktop (`rpd-labwc`) and is read after
every `lightdm.conf.d` drop-in, and the Raspberry Pi greeter has no session menu. `regolith-raspios-session` changes the
same settings raspi-config changes for its own sessions (`user-session`, `autologin-session`, the user's AccountsService
`XSession`). `sudo regolith-raspios-session rpd-labwc` goes back. Tested on a Raspberry Pi 5 with the desktop image:
Regolith after autologin and after a login through the Raspberry Pi greeter.
