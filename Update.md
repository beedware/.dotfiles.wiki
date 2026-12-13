# Core System

- [ ] `sudo xbps-install -Syu`
- [ ] `sudo xbps-remove -Oo`
- [ ] `flatpak update`
- [ ] `flatpak uninstall --unused`

## Optional maintenance

**Remove old Void kernels.** Check the running version with `uname -r`, list
installed images with `ls /boot/vmlinuz-*`, and list removable versions with
`vkpurge list`. Keep the running kernel and at least one other kernel you've
successfully booted. For each older version you no longer need, run
`sudo vkpurge rm VERSION` with the exact version from `vkpurge list`. If you use
GRUB, regenerate the boot menu with `sudo update-grub`.

**Repair Flatpak.** Run `flatpak repair` if the installation needs repair.

# Editors

- [ ] NeoVim: `:Lazy update`
- [ ] Emacs: `M-x conf/update-packages`

# Language Tooling

- [ ] `rustup update`
- [ ] `cargo install-update -a` if `cargo-update` is installed
- [ ] `tex-fmt` ([setup: `add/tex`](https://github.com/beedware/.dotfiles/blob/main/add/tex)): `cargo install tex-fmt --locked --force`
- [ ] `prettypst` ([setup: `add/typst`](https://github.com/beedware/.dotfiles/blob/main/add/typst)): `cargo install --git=https://github.com/antonWetzel/prettypst.git --locked --force`
- [ ] `volta install node@latest`
- [ ] `volta list`
- [ ] `add/ai`
- [ ] `pipx list`, `pipx upgrade-all`, `uv tool list`, `uv tool upgrade --all`
- [ ] `sdk selfupdate`, `sdk update`, `sdk upgrade`

# Pinned Downloads

Check the upstream release, update the version and any associated checksum in
the linked script, then rerun it.

- [ ] Vial: [`add/vial`](https://github.com/beedware/.dotfiles/blob/main/add/vial)
- [ ] Helium: [`add/helium`](https://github.com/beedware/.dotfiles/blob/main/add/helium)
- [ ] WayVR: [`add/wayvr`](https://github.com/beedware/.dotfiles/blob/main/add/wayvr)
- [ ] Faugus: [`add/faugus`](https://github.com/beedware/.dotfiles/blob/main/add/faugus)
- [ ] Heroic: [`add/heroic`](https://github.com/beedware/.dotfiles/blob/main/add/heroic)
- [ ] .NET SDK: [`add/dotnet`](https://github.com/beedware/.dotfiles/blob/main/add/dotnet)
- [ ] Flutter SDK: [`add/flutter`](https://github.com/beedware/.dotfiles/blob/main/add/flutter), then `flutter doctor`
- [ ] GHCup and Haskell tools: [`add/haskell`](https://github.com/beedware/.dotfiles/blob/main/add/haskell)
- [ ] Signal: [`add/signal`](https://github.com/beedware/.dotfiles/blob/main/add/signal)

# Source Trees And Auth

- [ ] void-packages: `./xbps-src bootstrap-update`
