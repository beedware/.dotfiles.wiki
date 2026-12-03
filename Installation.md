# Install Base Void Linux

These steps cover using `cfdisk` or `fdisk` to create partitions before
installing Void Linux.

List disks first so you do not partition the wrong device:

```bash
lsblk
cfdisk /dev/<DEVICE_NAME>
```

If prompted, choose `gpt` unless you specifically need legacy BIOS with `dos`.

Recommended layout for a UEFI system:

1. `512M` EFI System partition `/boot/efi`
2. `4G` swap partition `[SWAP]`
3. Remaining space for root `/`

Inside `cfdisk`:

- EFI partition: `EFI System`
- Swap partition: `Linux swap`
- Root partition: `Linux filesystem`

Formatting the partitions, or via `void-installer`:

```bash
mkfs.vfat -F 32 /dev/[BOOT_EFI]
mkswap /dev/[SWAP]
mkfs.ext4 /dev/[ROOT]
swapon /dev/[SWAP]
```

From the live image, log in as `root` and start the installer:

```bash
void-installer
```

Use the partitioning doc as the disk layout reference. After the install
finishes, reboot into the installed system.

# Clone the repository

Log in to the installed system and update XBPS first:

```bash
sudo xbps-install -Syu xbps
sudo xbps-install -Syu
```

And then the `README` for initial dependencies and steps after cloning this
repository to follow the next steps.

# Install a Desktop Environment

Install XFCE, Xorg, LightDM, PipeWire, Bluetooth, and NetworkManager:

```bash
add/xfce4
```

This script reboots when it finishes.

## Install Graphics Drivers

After rebooting, choose the script for the machine.

For NVIDIA systems:

```bash
cd ~/.dotfiles
add/nvidia
```

For AMD systems:

```bash
cd ~/.dotfiles
add/amd
```

These scripts reboot when they finish. Do not run both unless the machine
intentionally needs both driver stacks.

## Set Up GitHub And Codeberg

After rebooting, set up GitHub and Codeberg SSH:

```bash
cd ~/.dotfiles
add/github
add/codeberg
```

The script copies the new public key to the clipboard and waits while you add
it to GitHub and Codeberg.

## Install Script Dependencies

Install the package managers and language tools required by later `add/`
scripts as needed. Note that `add/flathub` reboots when it finishes. After `add/rust`, open 
a new shell or make sure `~/.cargo/bin` is on `PATH` before running scripts that require
`cargo`.

## Install Applications

Install the terminal and graphical applications after the dependency providers
above:

```bash
add/cli
add/gui
add/i3wm
```

This installs the general tools needed for common CLI workflows, development
and productivity. This does not install gaming related packages. To install
those, first make sure `add/flathub` has been run, then do:

```bash
add/gaming
```

### Optional additions

Run this on a QEMU/KVM host or guest:

```bash
add/qemu-kvm
```

For virt-manager guests, install and enable the SPICE agent for clipboard
sharing, display resizing, and desktop integration:

```bash
sudo xbps-install -S spice-vdagent
sudo ln -s /etc/sv/spice-vdagentd /var/service/
sudo reboot
```

Run this on laptops where TLP power management is wanted:

```bash
add/power
```

### Setup NeoVim

```bash
nvim --headless '+Setup' '+qa'
```