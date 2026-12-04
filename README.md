# mutter-patches

Personal patchset for GNOME Mutter (currently targeting `51.2` / CachyOS `mutter 51.2-1`).

## Patches

| Patch | Description | Status |
| --- | --- | --- |
| `0001-clutter-text-dont-grab-focus-on-empty-preedit.patch` | Do not grab key focus back to `ClutterText` when clearing preedit text on focus-out. | Local patch |
| `0002-wayland-do-not-override-client-cursors.patch` | Do not override Wayland client cursors (including hidden cursors) with the global startup wait cursor (`mutter#5149`). | Local patch |
| `0003-backends-native-scale-touchpad-scroll-speed.patch` | Scale touchpad finger scroll speed (`CLUTTER_SCROLL_SOURCE_FINGER`) to `0.7x`. | Personal preference |
