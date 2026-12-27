<p align="center">
  <a href="https://afterflow.org"><img src="./logo.png" alt="Afterflow logo" width="150"></a>
</p>

<h1 align="center">Afterflow</h1>

<p align="center">
  A cheat for Geometry Dash that fixes your early clicks.<br>
  If a click would kill you now but works a moment later, it waits for that moment.
</p>

<p align="center">
  <a href="https://github.com/afterflow-gd/afterflow/releases/latest"><img src="https://img.shields.io/github/v/release/afterflow-gd/afterflow?label=release&color=a855f7" alt="Latest release"></a>
  <a href="https://github.com/afterflow-gd/afterflow/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/afterflow-gd/afterflow/build.yml?branch=main&label=build" alt="Build status"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/afterflow-gd/afterflow?color=a855f7" alt="MIT license"></a>
</p>

<p align="center">
  <b><a href="https://github.com/afterflow-gd/afterflow/releases/latest/download/afterflow.prsevend.geode">Download</a></b> &nbsp;|&nbsp;
  <b><a href="https://afterflow.org">Website</a></b> &nbsp;|&nbsp;
  <b><a href="https://github.com/afterflow-gd/afterflow-ui">Afterflow UI</a></b> &nbsp;|&nbsp;
  <b><a href="./changelog.md">Changelog</a></b>
</p>

[![The website, with a level that shows an early click being moved](./docs/level.png)](https://afterflow.org)

> [!WARNING]
> **This is a cheat.** Runs with Afterflow on are not legit. Don't use it for rated levels, leaderboards or list records. Some levels and lists detect input buffers, and you can get flagged.

## The project

| | What it is | Where |
| --- | --- | --- |
| **Afterflow** | The mod itself, for Windows, macOS, Android and iOS | [This repository](https://github.com/afterflow-gd/afterflow) |
| **Afterflow UI** | The look of the Afterflow panel as a free kit for your own Geode mods | [Repository](https://github.com/afterflow-gd/afterflow-ui), [panel designer](https://afterflow-gd.github.io/afterflow-ui/) |
| **Website** | A playable level that shows the prediction at work, and a copy of the panel to try out | [afterflow.org](https://afterflow.org), [source](https://github.com/afterflow-gd/afterflow-gd.github.io) |

## Install

You need Geometry Dash 2.2091 and [Geode](https://geode-sdk.org/install/) 6 or newer.

1. Download [`afterflow.prsevend.geode`](https://github.com/afterflow-gd/afterflow/releases/latest/download/afterflow.prsevend.geode). The same file works on every system.
2. Put it in `geode/mods` inside your Geometry Dash folder.
3. Restart the game and press **F9**, or tap the **AF** button on a phone. A short tour shows you around.

Afterflow installs new versions by itself from the main menu. You can switch that off on the settings page to be asked first.

## How it works

The game runs at 240 ticks per second. When you press or let go, a hidden copy of your player tries that input right away, then one tick later, then two, and so on. The first try that survives is the one the game gets. If your click is fine already, it is sent at once.

- Works in every game mode: cube, ship, ball, UFO, wave, robot, spider and swing.
- Knows orbs, pads, gravity, size and speed portals, and the clicks between frames of Click Between Frames.
- Buffers two-player levels while one player is on screen. The dual parts use your own clicks.
- Leaves platformer levels alone.
- Never changes the level itself. The hidden copy runs on its own, and everything it touches is put back.

## Stages

A stage is the longest wait Afterflow may use. Short stages feel like your own clicks, long ones save more. **F6** goes to the next stage, and the last one you used is remembered.

| Stage | All modes | Wave | Longest wait |
| --- | --- | --- | --- |
| tight | 2 ticks | 2 ticks | 8 ms |
| quick | 4 ticks | 4 ticks | 17 ms |
| steady | 8 ticks | 8 ticks | 33 ms |
| flow | 16 ticks | 8 ticks | 67 ms |
| deep | 24 ticks | 12 ticks | 100 ms |
| wide | 32 ticks | 16 ticks | 133 ms |
| max | 40 ticks | 20 ticks | 167 ms |
| raw | off | off | your own clicks |

You can add four stages of your own, with names and up to 240 ticks.

## The panel

![The Afterflow panel, here on the website](./docs/panel.png)

**F9** opens the panel anywhere in the game. In a level, the game pauses until you close it.

| Page | What you do there |
| --- | --- |
| **Log** | See what happened to each click, and copy the log |
| **Stage** | Pick a stage, or make and rename your own |
| **Orbs** | Set how far a click may be moved for each of the 10 orbs, or turn an orb off |
| **Modes** | Give each game mode its own wait |
| **Settings** | Themes, panel style, size, language, import and export, updates |

There are 30 themes, five of them with snow, and three panel styles. The panel speaks English, Spanish, Vietnamese and Russian.

### Keys

| Action | Key |
| --- | --- |
| Next stage | F6 |
| Open or close the panel | F9 |
| Jump straight to a stage | not set |

You can change all of them in the mod settings in Geode. On Android and iOS, the draggable **AF** button opens the panel. A connected keyboard works too.

## Afterflow UI

Like the panel? [Afterflow UI](https://github.com/afterflow-gd/afterflow-ui) gives your own Geode mod the same look: a sidebar, switches, sliders, text fields, key bindings, themes and animations. It is one C++ header, and every setting saves itself.

[![A panel made with Afterflow UI](https://raw.githubusercontent.com/afterflow-gd/afterflow-ui/main/docs/panel.png)](https://afterflow-gd.github.io/afterflow-ui/)

```cpp
#include <afterflow-ui/afterflow-ui.hpp>

afui::Panel::open({ .title = "My Mod" }, [](afui::Panel& panel) {
    panel.page("general", "settings")
        .toggle("show trail", "show-trail", true)
        .slider("speed", "speed", 1.f, { .min = 0.5f, .max = 2.f, .step = 0.1f, .suffix = "x" });

    afui::settingsPage(panel);
});
```

[Design a panel in your browser](https://afterflow-gd.github.io/afterflow-ui/) and copy the code, or read the [guide](https://github.com/afterflow-gd/afterflow-ui#readme).

## Website

[**afterflow.org**](https://afterflow.org) lets you try the idea before you install anything. Jump with **W**, the up arrow or a click, and press **F9** for the menu. You can see every try of an early click, switch stages and test all 30 themes.

The site is plain HTML, CSS and JavaScript. Its [source](https://github.com/afterflow-gd/afterflow-gd.github.io) is open too.

## Terminal

On a computer, the **terminal** button in the panel opens the log in a window of its own.

<details>
<summary>How it works on Windows, macOS and Linux</summary>

The **enable terminal** setting shows or hides the terminal button; it defaults to on. The terminal isn't available on mobile.

The game runs as a Windows process under Proton so it can't start a Linux program directly. Afterflow writes a live log to `/dev/shm/afterflow-<user>/terminal.log` (where `<user>` is your Linux username) and drops a trigger file at `/dev/shm/afterflow-<user>/open-kitty`. `/dev/shm` is memory-backed, so the log and runtime files disappear on reboot; if `/dev/shm` is unavailable Afterflow falls back to `/tmp/afterflow-<user>`. A small systemd user service watches the trigger and toggles the real **kitty** window on the host while tailing that log.

On native Windows the terminal button launches **PowerShell** directly with a small WinForms log viewer (title `Afterflow`). The log is a transient `%TEMP%\afterflow-terminal-<pid>.log` opened with delete-on-close, so Windows removes it when the game exits. The viewer stays on top and tails the log. The systemd/kitty path is only used under Proton.

If the viewer doesn't appear, Afterflow writes the PowerShell error to the terminal log and the Geode console. If the game is in exclusive fullscreen, switch to borderless or windowed so the viewer can be raised above it.

On native macOS the terminal button opens **Terminal.app** with a Bash log viewer (title `Afterflow`) that tails `$TMPDIR/afterflow-<user>/terminal.log`. The runtime directory is per-user and temporary, and no service or extra dependency is needed.

The terminal captures **F6** and **F9** so key escape sequences aren't echoed. F6 forwards a stage cycle request to the game and F9 closes the terminal window. On Linux the kitty window maps F6 directly to a cycle helper, and on Windows the log viewer handles F6 itself. If you rebind the settings the in-game keys change but the terminal's capture keys stay F6/F9. The same capture works in the native Windows and macOS terminals.

The service files are no longer part of this repository. Get the last version of [`afterflow-terminal-watch.sh`](https://github.com/afterflow-gd/afterflow/blob/1ea283fde439f2cc418cce26eed6a097808c6336/afterflow-terminal-watch.sh) and [`afterflow-terminal.service`](https://github.com/afterflow-gd/afterflow/blob/1ea283fde439f2cc418cce26eed6a097808c6336/afterflow-terminal.service), then run this in the same folder:

```sh
install -Dm755 afterflow-terminal-watch.sh ~/.local/bin/afterflow-terminal-watch.sh
mkdir -p ~/.config/systemd/user
cp afterflow-terminal.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now afterflow-terminal.service
```

The service starts with your user session and reads the running compositor environment itself (Hyprland, Sway, Niri, KDE, GNOME, or X11), so you don't need to import Wayland variables manually. After updating, re-copy both the script and the unit, then run `systemctl --user daemon-reload`, `systemctl --user enable afterflow-terminal.service`, and `systemctl --user restart afterflow-terminal.service`. If the terminal button does nothing, check `/dev/shm/afterflow-<user>/watch.log`, `/dev/shm/afterflow-<user>/kitty.log`, and `journalctl --user -u afterflow-terminal.service`; `watch.log` records the detected Wayland and display values.

Requires `kitty` on Linux/Proton. Native Windows uses PowerShell and needs no service. On Hyprland the service also applies a floating centered window rule and raises the window above the game. On other compositors the log window still opens but placement is left to the window manager.

</details>

## Build it yourself

<details>
<summary>Requirements and commands</summary>

You need Geode SDK 6.0.0 or newer, CMake 3.29+ and the 2.2091 bindings. On Windows, use clang-cl (the Visual Studio clang toolset or LLVM) and Ninja for large translation units. If `build/` was previously configured with MSVC, delete it first so CMake picks up clang-cl.

```sh
# Linux cross compiling a Windows mod
export GEODE_SDK=/path/to/geode-sdk
export GEODE_BINDINGS_REPO_PATH=/path/to/geode-bindings   # only needed to use your own bindings checkout
geode build -p windows

# Windows (clang-cl + ninja)
set GEODE_SDK=C:\path\to\geode-sdk
set CC=clang-cl
set CXX=clang-cl
geode build --ninja

# macOS (native, builds arm64 and x86_64 by default)
export GEODE_SDK=/path/to/geode-sdk
geode build

# Android (requires the Android NDK)
export GEODE_SDK=/path/to/geode-sdk
geode build -p android
```

The packaged mod ends up in `build-win/` when cross compiling from Linux (`build/` on Windows and macOS) and it also gets copied into the game's `geode/mods` folder automatically.

</details>

## Help

Found a bug? [Open an issue](https://github.com/afterflow-gd/afterflow/issues) with the level, your stage, and the lines from the log page.

## Donate

If you enjoy Afterflow, you can support it with Solana (SOL):

`7RAZXVDjHTjXD8UPimfGwz7HzvBYgkmCZSe2tTxEsMEx`

## Credits

Made by the [Afterflow Team](https://github.com/afterflow-gd). Thanks to:

- Sevend (@pr7d)
- Dynamic mod
- Whitechocolate
- Click before frames
- Lucide.dev for icons

Afterflow is released under the [MIT license](./LICENSE). It is not affiliated with RobTop Games.
