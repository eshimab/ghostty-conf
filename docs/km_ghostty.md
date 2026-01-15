# Ghostty Configuration


### Keybind setup in config


### Keybinds for Windows/Splits in Ghostty

Based on Ghostty's default keybinds (from official docs and community sources), here's a comprehensive list of keybinds for working with windows, tabs, and splits. These are the default bindings - you can customize them in your config file.

#### Assumptions
- **Platform**: macOS (using Cmd/Super). On Linux/Windows, replace Cmd with Ctrl+Shift for similar functionality.
- **Modifiers**: Cmd = Super/Command, Ctrl = Control, Shift = Shift, Alt = Option/Alt.
- **Source**: Official Ghostty docs, defkey.com shortcuts, and community posts.

#### Windows
- **New Window**: `Cmd + Shift + N`
- **Close Window**: `Alt + F4` (or `Cmd + Shift + W` for current window)
- **Toggle Fullscreen**: `Ctrl + Enter`
- **Quit Ghostty**: `Cmd + Shift + Q`

#### Tabs
- **New Tab**: `Cmd + Shift + T`
- **Close Tab**: `Cmd + Shift + W`
- **Next Tab**: `Cmd + Shift + ]` (or `Cmd + Shift + →`)
- **Previous Tab**: `Cmd + Shift + [` (or `Cmd + Shift + ←`)
- **Go to Tab N**: `Cmd + Shift + N` (where N = 1-9)
- **Last Tab**: `Cmd + Shift + L`
- **Move Tab**: `Cmd + Shift + M` (then arrow keys to reposition)
- **Tab Overview** (Linux): `Cmd + Shift + O`

#### Splits
- **New Split Right**: `Cmd + Shift + O` (or `Cmd + D` on macOS)
- **New Split Down**: `Cmd + Shift + E` (or `Cmd + Shift + D` on macOS)
- **New Split Left**: `Cmd + Shift + Left` (directional)
- **New Split Up**: `Cmd + Shift + Up`
- **New Split Auto**: `Cmd + Shift + A` (splits along larger dimension)
- **Go to Split**: `Cmd + Shift + Arrow` (Up/Down/Left/Right to focus adjacent split)
- **Toggle Split Zoom**: `Cmd + Shift + Enter`
- **Resize Split**: `Cmd + Shift + R` then arrow keys (or mouse drag)
- **Equalize Splits**: `Cmd + Shift + =`
- **Close Split**: `Cmd + Shift + X` (or `Cmd + W` if last split in tab)

#### Additional Useful Keybinds
- **Command Palette**: `Cmd + Shift + P` (search and execute actions)
- **Reload Config**: `Cmd + Shift + ,`
- **Open Config**: `Ctrl + ,`

#### Customization Notes
- These are defaults; you can override them in `~/.config/ghostty/config`
- Example: `keybind = cmd+shift+d=new_split:down`
- Run `ghostty +list-keybinds --default` to see all current bindings
- On Linux, some features (like tab overview) require libadwaita 1.4+

If these don't work or you need help customizing them, let me know your platform and current config! You can test by running Ghostty and trying the shortcuts.
