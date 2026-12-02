# mutter-patches

Personal patchset for GNOME Mutter (currently tested on `51.1` / CachyOS `mutter 51.1-1`).

## Patches

| Patch | Description | Upstream Status |
| --- | --- | --- |
| `0001-wayland-surface-fix-commit-target-time.patch` | Fix handling of commit target time when merging Wayland surface state (`mutter#5140`). | Merged in `gnome-51` (`55b4d95a85`, included in `51.2`) |
| `0002-clutter-text-dont-grab-focus-on-empty-preedit.patch` | Do not grab key focus back to `ClutterText` when clearing preedit text on focus-out. | Local patch |
| `0003-wayland-do-not-override-client-cursors.patch` | Do not override Wayland client cursors (including hidden cursors) with the global startup wait cursor (`mutter#5149`). | Local patch |
| `0004-backends-native-scale-touchpad-scroll-speed.patch` | Scale touchpad finger scroll speed (`CLUTTER_SCROLL_SOURCE_FINGER`) to `0.7x`. | Personal preference |
