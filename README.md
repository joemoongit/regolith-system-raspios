# regolith-system-raspios

Metapackage for a complete Regolith system on Raspberry Pi OS (trixie, 64-bit), the counterpart of
`regolith-system-ubuntu` and `regolith-system-fedora`. Regolith's Debian trixie arm64 archive already
serves Raspberry Pi OS; this package adds what a Raspberry Pi OS Lite install lacks:

- a display manager (`lightdm`) and `xinit`;
- `gldriver-test`, Raspberry Pi's Xorg setup (display device selection and glamor check), which only
  Raspberry Pi's own desktop pulls in. Without it, Xorg on a Pi 4 or 5 shows a black screen.

```
sudo apt install regolith-system-raspios regolith-session-flashback regolith-look-lascaille
```
