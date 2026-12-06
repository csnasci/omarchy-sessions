# Omarchy Sessions

Get back to work, to your games or to your daily routine in one click.

Set up a workspace the way you like it (your editor here, the browser there, the chat in the corner) and save it as a session called *Work*, *Games* or *Study*. Later, one click on that session in the Omarchy bar reopens the same apps, **at the same size and in the same position, every time**. You don't have to open each app and drag windows around again.

![Sessions panel](preview.png)

- **Save Session** stores the apps open on the current workspace, with their size, position, tiling arrangement and floating windows.
- Each saved session is a card with its name and the icons of its apps. **Click a card** to restore it. The **✕** in the corner deletes it after a second click.
- A session opens on the current workspace if it is empty. Otherwise it opens on the first empty one, so it never mixes with what you already have open.
- While a session restores, a thin ring around the bar icon fills up as the apps appear. It ends in your theme's green when everything was placed, yellow when something was missing, and red when the restore failed.

## Install

```sh
omarchy plugin add https://github.com/csnasci/omarchy-sessions.git --enable
```

## Requirements

- Omarchy with **Hyprland 0.55 or newer using the Lua config** (`hyprland.lua`). Tested on Omarchy 4.5 with Hyprland 0.56.2.
- `python3`, `uwsm` (`uwsm-app`) and `gtk3` (`gtk-launch`). All of them ship with Omarchy.

## How it works

Saving records each window of the workspace: its class, position, size, whether it floats, and the `.desktop` entry that launches it (matched by `StartupWMClass`, then by file name).

Restoring takes three steps:

1. **Launch.** Every app opens through its `.desktop` entry with `uwsm-app -- gtk-launch <id>`, the same way Omarchy's launcher opens it. This covers web apps, Flatpaks and Electron apps without special cases.
2. **Wait.** The plugin waits for the real windows. Splash screens come and go, and some apps rename their window after it opens. Windows that land on another workspace are brought over.
3. **Arrange.** [hypr-layout](https://github.com/leftydevkit/hypr-layout) rebuilds the tiling tree, split ratios and floating geometry.

Apps are only ever started through an installed `.desktop` entry. An app with no `.desktop` entry is saved with its place in the layout but is not relaunched: the command line of its process is under the app's control, so the plugin never records or replays it.

Windows on other workspaces are never moved or closed. During the launch the plugin turns Hyprland's `misc:focus_on_activate` off, so an app cannot pull you to another workspace, and turns it back on afterwards.

Sessions live in `~/.local/share/omarchy-sessions/<name>.json`, readable only by you. Saves and deletes take a lock on that folder, so a save from the panel and one from the command line cannot mix. Logs of the last 30 runs live in `~/.local/state/omarchy-sessions/logs/`. Saving reads only the current workspace, and the logs hold app classes, never window titles. Since 1.0.4 the plugin deletes its own older logs that could hold titles from other workspaces. Versions up to 1.0.3 also let the bundled hypr-layout keep its run log in `~/.local/state/hypr-layout/`; the plugin leaves that folder alone, so delete it yourself if you don't use hypr-layout on its own.

## Keyboard and scripts

The panel's actions are also available over IPC, for keybindings or autostart:

```sh
omarchy-shell omarchy-sessions toggle            # open / close the panel
omarchy-shell omarchy-sessions save Work         # save the current workspace as "Work"
omarchy-shell omarchy-sessions restore Work      # restore it
omarchy-shell omarchy-sessions remove Work       # delete it
omarchy-shell omarchy-sessions list
```

The same commands work without the shell through `bin/omarchy-sessions list | save | restore | delete <name>`.

## Limitations

- **Single-window apps.** Some apps keep a single window, such as GNOME Disks, and Spotify or Discord in some setups. If one is already open on another workspace, it does not open a second window. The session then restores without it and the notification says where it is. Hyprland marks that workspace as urgent, which shows as red in the workspace widget.
- **Omarchy's agent terminal** (`omarchy-agent`, Super + Shift + Ctrl + A) has no `.desktop` entry yet, so it is not relaunched. See below for a workaround.
- **Terminals** come back as fresh terminals. What ran inside them, and their working directory, is not restored.
- **App state** is the app's own business. A restore reopens apps; it does not reopen documents or tabs unless the app does that by itself.

### Restoring an app that has no `.desktop` entry

You can write the entry yourself. The plugin still only runs what an installed `.desktop` entry says, and this one is yours.

Omarchy's agent terminal is the common case: it opens with the app-id `org.omarchy.agent`, and Omarchy does not ship an entry for it yet ([omacom/omarchy#13777](https://github.com/omacom/omarchy/pull/13777) adds one). Until then, save this as `~/.local/share/applications/org.omarchy.agent.desktop`:

```ini
[Desktop Entry]
Type=Application
Name=Agent
Comment=Omarchy coding agent
Exec=omarchy-agent
TryExec=omarchy-agent
Icon=utilities-terminal
Terminal=false
StartupWMClass=org.omarchy.agent
NoDisplay=true
```

Then save the session again. `StartupWMClass` must match the window's class (`hyprctl clients` shows it), and `NoDisplay=true` keeps the entry out of the app launcher. The same recipe works for any app that runs under its own class. Once Omarchy ships its own entry, delete yours, since a file in `~/.local/share/applications` takes precedence over the system one.

## Remove

```sh
omarchy plugin remove io.github.csnasci.sessions
rm -rf ~/.local/share/omarchy-sessions ~/.local/state/omarchy-sessions   # saved sessions and logs, if you want them gone
```

## Credits

The layout engine is a vendored copy of [hypr-layout](https://github.com/leftydevkit/hypr-layout) by leftydevkit (MIT, commit `f51756f`), with local changes listed in [`vendor/hypr-layout.patch`](vendor/hypr-layout.patch):

1. Floating windows are no longer counted as tiles, so arrangement is not skipped ([leftydevkit/hypr-layout#1](https://github.com/leftydevkit/hypr-layout/issues/1)).
2. `splitratio` is applied as an exact value. On Hyprland 0.56 a bare value is a delta (same issue).
3. `HYPR_LAYOUT_POOL_WORKSPACE` limits window reuse, and saving, to one workspace.
4. `HYPR_LAYOUT_NO_NOTIFY`, `HYPR_LAYOUT_NO_LAUNCH` and `HYPR_LAYOUT_NO_RUN_LOG` turn off its notifications, its app launching and its own run log; the plugin handles those itself.

Its license is in [`vendor/LICENSE.hypr-layout`](vendor/LICENSE.hypr-layout).

## License

MIT
