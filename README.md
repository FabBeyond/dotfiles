# dotfiles

Configs for the [niri](https://github.com/YaLTeR/niri) compositor and the
[serpantinum](https://github.com/ilyamiro/serpantinum) desktop.

## Contents

| Package       | Files                                                                 |
|---------------|-----------------------------------------------------------------------|
| `niri`        | `~/.config/niri/config.kdl`                                           |
| `serpantinum` | `~/.config/serpantinum/settings.json`                                 |
|               | `~/.config/niri.serpantinum/` (niri config used by serpantinum)       |
|               | `~/.config/environment.d/serpantinum-{qt,portal}.conf`                |

`settings.json` has its `general.location` block stripped; serpantinum
re-fetches it automatically.

## Install

With [GNU stow](https://www.gnu.org/software/stow/) (symlinks into `$HOME`):

```sh
git clone <this repo> ~/dotfiles
cd ~/dotfiles
stow niri serpantinum
```

Move or delete any existing files first, otherwise stow will refuse to
overwrite them.

Or just copy:

```sh
cp -r niri/.config/. serpantinum/.config/. ~/.config/
```
