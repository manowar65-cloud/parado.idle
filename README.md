# parado.idle

Omarchy idle service with one extra setting: locks screen even with wake locks.

Stock Omarchy idle honors those wake locks, so the screensaver and lock never
start. This plugin replaces `omarchy.idle` and defaults to ignoring them.

Based on Omarchy's built-in idle service.

## Install

```bash
omarchy plugin add https://github.com/manowar65-cloud/parado.idle.git --enable
omarchy restart shell
```

Enabling it turns off the built-in `omarchy.idle`. Removing it restores the
built-in.

## Settings

In `~/.config/omarchy/shell.json`:

```json
"idle": {
  "screensaver": 150,
  "lock": 300,
  "respectInhibitors": false
}
```

| Key | Default | Meaning |
|---|---|---|
| `screensaver` | `150` | Seconds idle before screensaver |
| `lock` | `300` | Seconds idle before lock (screen off follows lock) |
| `respectInhibitors` | `false` | `false` = lock anyway. `true` = stock Omarchy (Chrome can block lock) |

Stay-awake (coffee-cup indicator) still prevents lock when it is on.

## Omarchy 4.6

Version 1.2.0 is rebased on Omarchy 4.6's idle service. 4.6 replaced the
terminal screensaver with a native Wayland one, which is a layer surface, so
the old Hyprland window tracking never saw it and could cancel the lock cycle.
4.6 detects the screensaver through its process instead. 4.6 also added a
D-Bus `org.freedesktop.ScreenSaver` inhibitor helper; `respectInhibitors`
now controls that too (false = ignore app wake locks). The IPC handler uses
4.6's `ShellIpc` so `omarchy-shell idle ...` reaches this plugin.

## IPC

`omarchy shell idle ...` (or `omarchy-shell idle ...`):

| Method | Description |
|---|---|
| `status` | JSON state (`stayAwake`, `respectInhibitors`, `lock`, `screensaver`, ...) |
| `debug` | same as `status` |
| `enable` | re-enable idle |
| `disable` | disable idle (stay-awake) |
| `toggle` | toggle idle |
| `setConfig '{"lock":900,"screensaver":450,"respectInhibitors":false}'` | write a partial idle config to `shell.json`. Applies only `lock`, `screensaver`, `respectInhibitors`; everything else is rejected. The service re-reads the file and applies changes live. |

## License

MIT. Idle detection is derived from Omarchy (also MIT).
