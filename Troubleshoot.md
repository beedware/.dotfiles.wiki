Desktop fixes, system setup notes, and laptop configuration for Void Linux.

# Thunar Media Handling Under i3

Some desktop components expect a DBus session. If Thunar volume or media
handling does not work when launching i3 from LightDM, create an i3 desktop
entry that starts i3 under `dbus-run-session`.

Place it with the other X sessions, usually under `/usr/share/xsessions/`:

```desktop
[Desktop Entry]
Name=i3
Comment=improved dynamic tiling window manager
Exec=dbus-run-session -- i3
TryExec=i3
Type=XSession
X-LightDM-DesktopName=i3
DesktopNames=i3
Keywords=tiling;wm;windowmanager;window;manager;
```

# elogind Is Already Running

Void Linux can report that `elogind` is already running if the service is linked
incorrectly or started elsewhere.

If `/var/service/elogind` is the problem, unlink it and let the active session
manager own the process:

```bash
sudo unlink /var/service/elogind
```

If `unlink` reports that the path is not a symlink, inspect it before removing
anything.

# Default Application MIME Error

If setting a default application fails with an error like:

```text
Failed to set default application for "<file>".
Failed to create file "../.dotfiles/.config/mimeapps.list.XXXXXX": No such file or directory.
```

The live file may be a relative symlink from `~/.config/mimeapps.list` into the
dotfiles repo. Some GUI tools fail when creating a temporary file beside that
relative symlink target.

Ensure the dotfiles config directory exists, then replace the symlink with an
absolute one:

```bash
ln -sfn ~/.dotfiles/.config/mimeapps.list /home/beed/.config/mimeapps.list
```

Verify temp-file creation works next to the target:

```bash
tmp=$(mktemp ~/.dotfiles/.config/mimeapps.list.XXXXXX) && rm "$tmp"
```

# SPICE Agent In Virtual Machines

For Void guests in virt-manager, install and enable the SPICE agent so clipboard,
display resizing, and desktop integration work properly:

```bash
sudo xbps-install -S spice-vdagent
sudo ln -s /etc/sv/spice-vdagentd /var/service/
sudo reboot
```

# Root Bashrc

`.bashrc.root` is the Bash config intended for the root user. It is ignored by
Stow, so install it explicitly when root should use it:

```bash
sudo cp ~/.dotfiles/.bashrc.root /root/.bashrc
```

# GRUB OS Prober

If GRUB needs to detect other installed operating systems, enable OS probing and
regenerate the boot menu.

Make sure `/etc/default/grub` contains:

```conf
GRUB_DISABLE_OS_PROBER=false
```

Then run:

```bash
sudo os-prober
sudo update-grub
```

# Wi-Fi DNS Fallback

For temporary DNS troubleshooting, add public resolvers to `/etc/resolv.conf`:

```conf
nameserver 1.1.1.1
nameserver 8.8.8.8
```

Network managers may overwrite this file, so treat it as a quick diagnostic or
fallback rather than permanent configuration.

# Sudo Password Feedback

To show visual feedback while typing a `sudo` password, edit sudoers safely:

```bash
sudo visudo
```

For all users, add:

```sudoers
Defaults pwfeedback
```

For one user, add:

```sudoers
Defaults:<USER> pwfeedback
```

# Vial Udev Rule

Vial-compatible keyboards need a udev rule so the current user can access the
device without running Vial as root.

Use the current rule from the Vial Linux manual:

```bash
export USER_GID="$(id -g)"
sudo --preserve-env=USER_GID sh -c 'echo "KERNEL==\"hidraw*\", SUBSYSTEM==\"hidraw\", ATTRS{serial}==\"*vial:f64c2b3c*\", MODE=\"0660\", GROUP=\"$USER_GID\", TAG+=\"uaccess\", TAG+=\"udev-acl\"" > /etc/udev/rules.d/59-vial.rules && udevadm control --reload && udevadm trigger'
```

Reference: <https://get.vial.today/manual/linux-udev.html>

# Brightness At Startup

To set display brightness during boot, add a brightness command to
`/etc/rc.local`:

```bash
sudo -E nvim /etc/rc.local
```

Example command:

```bash
brightnessctl set 100%
```

# i3 Scratchpad Terminal

This optional i3 recipe creates a dedicated scratchpad terminal. The terminal
starts with a unique window class, i3 moves it to the scratchpad automatically,
and a binding toggles it when needed.

Example using Alacritty:

```i3
exec --no-startup-id alacritty --class scratchterm,scratchterm

for_window [class="scratchterm"] floating enable
for_window [class="scratchterm"] move scratchpad

bindsym $mod+minus [class="scratchterm"] scratchpad show, move position center
```

Use a binding that does not conflict with the main i3 config.

# tmux Copy To X11 Clipboard

For X11 sessions, copy tmux selections to the system clipboard with `xclip`:

```tmux
set -g mouse on
set -g set-clipboard off

bind-key -T copy-mode-vi y send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"
bind-key -T copy-mode y send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"

bind-key -T copy-mode-vi Enter send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"
bind-key -T copy-mode Enter send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"

bind-key -T copy-mode-vi MouseDragEnd1Pane send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"
bind-key -T copy-mode MouseDragEnd1Pane send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"
```

If existing copy-mode bindings already exist, replace them instead of adding
duplicates.

# Lid Suspend

For laptop suspend behavior, disable the `acpid` service and let
`xfce4-power-manager` handle lid close:

```bash
sudo rm /var/service/acpid
```

Then make sure `/etc/elogind/logind.conf` contains:

```ini
[Login]
HandleLidSwitch=suspend
HandleLidSwitchExternalPower=suspend
HandleLidSwitchDocked=ignore
```

# TLP Power Profiles

Useful manual TLP power profile commands:

```bash
sudo tlp power-saver
sudo tlp balanced
sudo tlp performance
```

# X11 Touchpad

For a generic X11/libinput touchpad configuration, create:

```text
/etc/X11/xorg.conf.d/30-touchpad.conf
```

Example:

```conf
Section "InputClass"
    Identifier "touchpad"
    MatchIsTouchpad "on"
    Driver "libinput"
    Option "Tapping" "on"
    Option "ClickMethod" "clickfinger"
    Option "ScrollMethod" "twofinger"
    Option "NaturalScrolling" "true"
EndSection
```
