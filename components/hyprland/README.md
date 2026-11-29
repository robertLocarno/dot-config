# Hyprland

Symlink `./hypr/` to `~/.config/hypr/`

Install the following plugins:
- Noctalia
- hyprlock: `pacman -S hyprlock`
- hyprsysteminfo: `pacman -S hyprsysteminfo`
- hyprpolkitagent: `pacman -S hyprpolkitagent`
- hyprshutdown: `pacman -S hyprshutdown`
- hyprtoolkit: `pacman -S hyprtoolkit`

Also remember to configure the wallpapers for hyprpaper & hyprlock. Probably need to find a way for per-device config.

To fix primary monitor, use `xrandr --output DP-1 --primary`.
