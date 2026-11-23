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

# Root Bashrc

`.bashrc.root` is the Bash config intended for the root user. It is ignored by
Stow, so install it explicitly when root should use it:

```bash
sudo cp ~/.dotfiles/.bashrc.root /root/.bashrc
```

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

If lid-close handling conflicts with the desktop power manager, check whether
`acpid` is also handling lid events. When using `xfce4-power-manager`, disable
the conflicting runit service by unlinking its service symlink:

```bash
sudo unlink /var/service/acpid
```

Inspect the path first. If it is not a symlink, do not remove it blindly.
Keep the desired lid actions in `/etc/elogind/logind.conf`.
