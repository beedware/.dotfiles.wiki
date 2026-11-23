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
- [ ] `ghcup upgrade`, `ghcup tui`, `ghcup install ghc --set recommended`, `ghcup install cabal latest`, `ghcup install stack latest`, `cabal update`
- [ ] `sdk selfupdate`, `sdk update`, `sdk upgrade`
- [ ] `flutter upgrade`, `flutter precache`, `flutter doctor`

# Pinned Downloads

For each item, check the upstream release, edit the pinned values in the listed
`add/` script, then run the install command.

- [ ] Zed
- [ ] Vial
- [ ] Helium
- [ ] WayVR
- [ ] Faugus
- [ ] Heroic
- [ ] .NET SDK
- [ ] Flutter SDK
- [ ] GHCup
- [ ] SDKMAN

# Source Trees And Auth

- [ ] void-packages: `./xbps-src bootstrap-update`
