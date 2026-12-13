# Install Base Void Linux

Recommended layout for a UEFI system:

1. `512M` EFI System partition `/boot/efi`
2. `4G` swap partition `[SWAP]`
3. Remaining space for root `/`

## Use the installer

From the live image, log in as `root` and run `void-installer`. Use its
partitioning and filesystem steps with the layout above. Reboot after the
installation finishes.

## Alternative: prepare the partitions manually

Use `lsblk` to identify the target disk, then partition it with `cfdisk` or
`fdisk`. On UEFI, choose `gpt` and use the partition types `EFI System`,
`Linux swap`, and `Linux filesystem`.

Replace the example device paths below with the partitions you just created.
Formatting erases their contents.

```bash
mkfs.vfat -F 32 /dev/BOOT_EFI
mkswap /dev/SWAP
mkfs.ext4 /dev/ROOT
swapon /dev/SWAP
```

Use these filesystems in the rest of your installation without formatting them
again.

# Clone the repository

Log in to the installed system and update XBPS first:

```bash
sudo xbps-install -Syu xbps
sudo xbps-install -Syu
```

Follow the [README quick start](https://github.com/beedware/.dotfiles#quick-start)
to clone and apply the dotfiles. Run the scripts below from `~/.dotfiles`.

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

## Set Up GitHub

After rebooting, run `add/github` and follow its SSH key prompt. `add/cli`
handles Codeberg setup later.

## Install Script Dependencies

Run `add/node` and `add/rust` before `add/cli`. If `npm` or `cargo` isn't on
`PATH` yet, open a new login shell or sign out and back in. Run `add/flathub`
before `add/gui` or `add/gaming`; it reboots when it finishes.

## Install Applications

Install the terminal and graphical applications after the dependency providers
above:

```bash
add/cli
add/gui
add/i3wm
```

`add/cli` also runs `add/power`, which installs and enables TLP. For gaming
packages, run `add/gaming`.

### Optional additions

Run `add/qemu-kvm` and choose `host` or `guest`. Guest mode installs and starts
the SPICE agent for clipboard sharing and display resizing.

### Setup NeoVim

```bash
nvim --headless '+Setup' '+qa'
```
