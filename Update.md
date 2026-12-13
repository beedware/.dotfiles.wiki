# Core System

- [ ] `sudo xbps-install -Syu`
- [ ] `sudo xbps-remove -Oo`
- [ ] `flatpak update`
- [ ] `flatpak uninstall --unused`
- [ ] `flatpak repair`

# Editors

- [ ] NeoVim: `:Lazy update`
- [ ] Emacs: `M-x conf/update-packages`

# Language Tooling

- [ ] `rustup update`
- [ ] `cargo install-update -a`
- [ ] `tex-fmt`: `cargo install tex-fmt --locked --force`
- [ ] `prettypst`: `cargo install --git=https://github.com/antonWetzel/prettypst.git --locked --force`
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
