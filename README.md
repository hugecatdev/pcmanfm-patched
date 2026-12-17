# pcmanfm-patched

Personal GTK3 fork of official [lxde/pcmanfm](https://github.com/lxde/pcmanfm) (`1.4.0`, based on commit `ffa5f0d`), with transparency improvements, a few UI additions, upstream bug fixes, and `--desktop` support tailored for X11 tiling window managers like `dwm` with `picom`.

> **Note:** This is a personal, opinionated fork. Tested primarily on Arch Linux with `dwm`, `picom` v13, GTK 3.24, and `libfm` 1.4.1 (X11).

<!-- Add screenshots here before publishing, e.g.:
![Main window](screenshots/main.png)
![Desktop mode](screenshots/desktop.png)
-->

## Changes over upstream

### UI & Transparency
- **RGBA transparency across windows and dialogs:** enables a 32-bit RGBA visual and `app-paintable` on all `GTK_WINDOW_TOPLEVEL` windows and dialogs (including `libfm-gtk3` dialogs) when a compositor provides one.
- **Toggle menu bar (`Ctrl+M`):** hides/shows the `GtkMenuBar` while keeping keyboard accelerators active; persisted in `pcmanfm.conf` (`[ui] show_menubar=1`).
- **Disk usage bar in the status bar:** borderless Cairo-drawn pill bar that stays visible on transparent GTK themes, showing `free / total` inline (full details in the tooltip), with amber (`>= 75%`) and red (`>= 90%`) thresholds.
- **Circular disk usage rings in the Places sidebar:** Dolphin-style Cairo progress arcs next to mounted native volumes, `/`, and `Home` (when `Home` is a separate mount or `/` is hidden), queried asynchronously via GIO with a 10-second cache.

### Desktop mode (`pcmanfm --desktop`)
- **Transparent wallpaper mode:** adds `wallpaper_mode=transparent` (also available in Desktop Preferences), drawing a 32-bit transparent window without touching `_XROOTPMAP_ID` or an external wallpaper. Switching back to an image/color renders via Cairo to avoid X11 `BadMatch` on 32-bit windows.
- **Minimal WM / `dwm` compatibility:** checks `_NET_SUPPORTED` for `_NET_WM_WINDOW_TYPE_DESKTOP`; when unsupported, uses `override_redirect`, sets `_NET_WM_WINDOW_TYPE_DESKTOP` and `WM_WINDOW_ROLE=pcmanfm-desktop`, and detects top/bottom unmanaged or dock bars to inset the icon working area.
- **Stacking above `conky`:** keeps the desktop window directly above visible `conky*` windows (matched case-insensitively by `WM_CLASS` prefix) while remaining strictly below all other windows and bars, reacting to `MapNotify`/`ConfigureNotify` on the root window.
- **Auto-snap icons to grid:** automatically snaps dropped icons to the `cell_w × cell_h` grid with collision avoidance (nearest free cell for single and multi-item drags, LTR/RTL aware). Toggled via right-click on desktop → **Snap Icons to Grid** (enabling snaps existing pinned icons) and persisted as `snap_to_grid`.

### Bug fixes & quality of life
- **Disk-full (`ENOSPC`) config protection:** wraps `libfm.conf` saving via an in-memory buffer (`memfd_create`, with temp-file fallback), validates the `GKeyFile` (`[config]` and `[ui]`), skips no-op writes, saves atomically via `g_file_set_contents`, and maintains `.bak` backups to recover empty/corrupt `libfm.conf` and `pcmanfm.conf` on startup.
- **Smart path bar trimming:** strips leading Unicode whitespace as you type/paste, and strips trailing whitespace on `Enter` / **Go** only if the untrimmed local path does not actually exist (never `stat`s remote URIs; also handles trailing spaces after `~`).
- **Desktop drag-and-drop fix:** fixes icons vanishing permanently on drop by handling `drag-drop` before `FmDndDest`'s handler (which otherwise calls `gtk_drag_finish(FALSE)` when dropping onto empty desktop where `dest_file == NULL`), moving same-widget items directly without a `SelectionRequest` round-trip, registering DnD on the `override_redirect` window, and clearing `dragging` in `drag_end`.
- **Desktop tooltips fix:** replaces `tooltip-text` updates inside `paint_item()` (which stuck tooltips to the entire desktop window) with a proper `query-tooltip` handler bound to each icon's rectangle, shown only when a label is actually ellipsized, and cleared on leave/click/drag/focus-out.
- **Stray type-ahead search fix:** disables automatic type-ahead search in `override_redirect` mode (`Ctrl+F` still opens search explicitly), ignores modifier keys/combos and non-printable keys elsewhere, closes the search popup on click/focus-out, and only claims X11 input focus on left-clicking an icon (releasing it with the event timestamp on empty click or pointer leave).

## Opinionated defaults

The following defaults differ from upstream and can be changed in your config or UI:

- `wallpaper_mode=transparent` (in `data/pcmanfm.conf` and default desktop config)
- `snap_to_grid=1` (toggle via desktop context menu → **Snap Icons to Grid**)
- Desktop stacking keeps `conky*` windows below `FmDesktop` (no-op if `conky` is not running)

## Build & install

### Dependencies

From `configure.ac` (GTK3 build): `gtk+-3.0`, `libfm >= 1.0`, `libfm-gtk3 >= 1.0.1`, `glib-2.0`, `gio-unix-2.0 >= 2.18.0`, `pango >= 1.20.0`, `libx11`, plus `autoconf`, `automake`, `intltool`, `pkg-config`, and a C compiler.

On Arch Linux:

```bash
sudo pacman -S --needed base-devel intltool gtk3 libfm-gtk3 libx11
```

### Compile

```bash
./autogen.sh
./configure --with-gtk=3 --prefix=/usr --sysconfdir=/etc
make -j"$(nproc)"
sudo make install
```

### Run desktop mode

```bash
pkill -x pcmanfm; sleep 0.3; pcmanfm --desktop &
```

## Compositor setup (`picom`)

To keep the transparent desktop window crisp (no background blur or fade on the desktop itself while keeping blur on normal `pcmanfm` windows):

**picom v12+ (`rules` syntax):**

```cfg
{
  match = "window_type = 'desktop' || role = 'pcmanfm-desktop'";
  blur-background = false;
  fade = false;
},
```

**Older picom (`*-exclude` syntax):**

```cfg
blur-background-exclude = [
  "window_type = 'desktop'",
  "role = 'pcmanfm-desktop'"
];
fade-exclude = [
  "window_type = 'desktop'",
  "role = 'pcmanfm-desktop'"
];
```

## License

This project retains the upstream license: **GNU General Public License v2 or later** — see [COPYING](COPYING). All credit for PCManFM goes to the upstream [LXDE](https://github.com/lxde/pcmanfm) authors and contributors.
