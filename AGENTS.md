# deckpad

Turns a Steam Deck's controls into a Steam Controller on another Linux PC (network, USB-C gadget, Bluetooth).
BTRC program in `src/`, tests in `tests/`, Nix package and NixOS module in `nix/`, shortcut art in `resources/`.

## Build, run, test

- `nix build .#deckpad` builds the program; `nix build .#screen`, `.#tray`, `.#artwork` build the rest.
- `btrc-build task testkit` links btrc's testkit at `tests/testkit` before a local `btrc-build`.
- `btrc-build task lint`, `btrc-build task unit`, `btrc-build task vm` run the flake checks
  (`.github/ci/checks.sh`). `vm` boots NixOS guests and needs KVM.
- Linux only (`x86_64-linux`, `aarch64-linux`). On hardware, verify as root with `deckpad check 5` on the Deck
  and `deckpad measure 10` on the PC.

## Rules

- Commits are signed through 1Password (op-ssh-sign). Never bypass signing.
- Host writes must never reach the Deck's real controller firmware.
