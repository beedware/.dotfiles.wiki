# Install Base Void Linux

Boot the Void Linux live image, log in as `root`, and run:

```bash
void-installer
```

For UEFI systems, use GPT with the following partition layout:

| Size      | Filesystem | Mount point |
|-----------|------------|-------------|
| 512M      | FAT32      | `/boot/efi` |
| 4G        | Swap       | `[SWAP]`    |
| Remaining | ext4       | `/`         |

Complete the installation and reboot into the installed system.

Update XBPS and the system:

```bash
sudo xbps-install -Syu xbps
sudo xbps-install -Syu
```

Follow the README.md in this repository to clone and apply the dotfiles.

# Next Steps

Run the following scripts from `~/.dotfiles` as needed.

- `add/xfce4` - XFCE, Xorg, LightDM, PipeWire, Bluetooth and NetworkManager.
- `add/nvidia` - NVIDIA graphics drivers.
- `add/amd` - AMD graphics drivers.
- `add/i3wm` - i3 window manager.
- `add/github` - GitHub and SSH key setup.
- `add/cli` - Includes Codeberg setup.
- `add/cli` - Command-line applications and TLP power management.
- `add/gui` - Graphical applications.
- `add/gaming` - Gaming applications.
- `add/qemu-kvm` - Virtualization with host and guest options.

> **Note:** The XFCE, graphics driver and Flathub scripts automatically
> reboot the system.