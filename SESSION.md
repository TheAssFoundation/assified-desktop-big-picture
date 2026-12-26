# 2026-12-26 • 1.0.2

The saved HDR switch now decides alone: `ENABLE_HDR_WSI`, `DXVK_HDR` and `PROTON_ENABLE_HDR` are set to 1 or 0, whatever the desktop had set before. Checked with every combination of switch and inherited value (1.0.1 wrong in 4 of 6, 1.0.2 right in 6 of 6) and in two offscreen Gamescope 3.17.4 starts with a stand-in for Steam. Not checked in this round: a full Steam session on a television.

# 2026-12-20 • 1.0.0

Captured the working desktop launcher, private hook, artwork, menu entries and wrappers directly. Only install paths changed. The legacy per-user installer generates a different return wrapper and is excluded. The maintainer confirmed metrics, FPS and return to desktop on the original install. Next check the AUR build on a fresh desktop without local overrides.
