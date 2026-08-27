# HyprSwapper

A lightweight bash script for Hyprland that swaps all windows (clients) between the current workspace and a specified target workspace.

It uses `hyprctl eval` to ensure the operation happens almost instantaneously, moving windows silently to minimize visual clutter during the swap.

## Dependencies

Make sure you have the following installed on your Arch system:

* **Hyprland**
* **jq** (required for JSON parsing)
* **libnotify** (optional, for error notifications)

To install dependencies on Arch Linux:

```bash
sudo pacman -S jq libnotify
```

## Installation

1. Clone this repository:

    ```bash
    git clone https://github.com/xabierprg/HyprWSwapper.git
    cd HyprWSwapper
    ```

2. Make the script executable:

    ```bash
    chmod +x swap_workspaces.sh
    ```

## Usage

Run the script passing the target workspace ID as an argument:

```bash
./swap_workspaces.sh <target_workspace_id>
```

### Hyprland Configuration (`hyprland.conf`)

You can bind this script to a key combination to quickly swap contents.

Add the following to your `hyprland.conf`, adjusting the path to where you saved the script:

```ini
# Example: Swap current workspace with Workspace 1-5 using Super+Alt+CTRL+[1-5]

hl.bind(mainMod .. " + " .. "ALT" .. " + " .. "CTRL" .. " + " .. 1, hl.dsp.exec_cmd("~/.config/hypr/scripts/hyprswapper/swap_workspace.sh 1"))
hl.bind(mainMod .. " + " .. "ALT" .. " + " .. "CTRL" .. " + " .. 2, hl.dsp.exec_cmd("~/.config/hypr/scripts/hyprswapper/swap_workspace.sh 2"))
hl.bind(mainMod .. " + " .. "ALT" .. " + " .. "CTRL" .. " + " .. 3, hl.dsp.exec_cmd("~/.config/hypr/scripts/hyprswapper/swap_workspace.sh 3"))
hl.bind(mainMod .. " + " .. "ALT" .. " + " .. "CTRL" .. " + " .. 4, hl.dsp.exec_cmd("~/.config/hypr/scripts/hyprswapper/swap_workspace.sh 4"))
hl.bind(mainMod .. " + " .. "ALT" .. " + " .. "CTRL" .. " + " .. 5, hl.dsp.exec_cmd("~/.config/hypr/scripts/hyprswapper/swap_workspace.sh 5"))
```
