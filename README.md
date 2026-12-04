# awrap

Run an executable in a confined [bubblewrap](https://github.com/containers/bubblewrap) sandbox.

The program can access standard system paths (`/usr`, `/etc`, `/bin`, `/lib`, ...) read-only and the current working directory read-write. The home directory is not accessible.

## Requirements

- Linux with `bubblewrap` installed
- Python 3
- Unprivileged user namespaces enabled. If they are not, `awrap` prints setup guidance (e.g. an AppArmor profile on Ubuntu 23.10+).

## Usage

```
awrap [OPTIONS] [--] COMMAND [ARGS...]
```

| Option | Effect |
| --- | --- |
| `--bind DIR` | Also mount `DIR` read-write |
| `--ro-bind DIR` | Also mount `DIR` read-only |
| `--ro` | Mount the current directory read-only |
| `--no-net` | Disable network access |
| `--dry-run` | Print the bwrap command instead of running it |

```
awrap python3 script.py
awrap --no-net -- curl https://example.com
awrap pi
```

## Known apps

For `opencode`, `claude` and `pi`, `awrap` automatically binds their config, data and install directories plus `~/.gitconfig`. The lists live in `APP_BINDS` in `awrap`; edit them to change what each app can see. Missing required directories are created.
