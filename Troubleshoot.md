# tmux copy to the X11 clipboard

If tmux selections don't reach the desktop clipboard in an X11 session, use
`xclip` for copy mode:

```tmux
set -g set-clipboard off

bind-key -T copy-mode-vi y send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"
bind-key -T copy-mode y send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"

bind-key -T copy-mode-vi Enter send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"
bind-key -T copy-mode Enter send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"

bind-key -T copy-mode-vi MouseDragEnd1Pane send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"
bind-key -T copy-mode MouseDragEnd1Pane send-keys -X copy-pipe-and-cancel "xclip -in -selection clipboard"
```

Replace any existing copy-mode bindings for these keys.

# Hold NVIDIA driver packages on Void

If you need to stay on a known-good NVIDIA driver release, hold the driver
packages you have installed. Check their names with `xbps-query -l | grep nvidia`;
omit packages you don't have, and substitute the names for your driver series
if they differ from this example.

```bash
sudo xbps-pkgdb -m hold nvidia nvidia-dkms nvidia-firmware nvidia-gtklibs nvidia-libs nvidia-libs-32bit
xbps-query -H
```

When you're ready to resume driver updates, unhold the same packages:

```bash
sudo xbps-pkgdb -m unhold nvidia nvidia-dkms nvidia-firmware nvidia-gtklibs nvidia-libs nvidia-libs-32bit
```

# Lid suspend service conflict

If lid-close handling conflicts with the desktop power manager, check whether
`acpid` is also handling lid events. If it conflicts with `xfce4-power-manager`,
inspect `/var/service/acpid` and confirm it's a runit service symlink before
unlinking it:

```bash
sudo unlink /var/service/acpid
```

Keep the desired lid actions in `/etc/elogind/logind.conf`.
