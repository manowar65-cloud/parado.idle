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

## License

MIT. Idle detection is derived from Omarchy (also MIT).
