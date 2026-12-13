# Deck Pad

[github.com/schiffy-gaming/deckpad](https://github.com/schiffy-gaming/deckpad)

Turns a Steam Deck's built-in controls into a 2026 Steam Controller on another Linux PC over Wi-Fi/Ethernet, USB-C, or Bluetooth.

Written in BTRC, `deckpad` exposes both sticks, both trackpads, all four back buttons, gyro, stick touch, rumble, and trackpad haptics directly to Steam Input on the PC. Reports are never queued: slow links skip stale frames so latency stays low (measured on a Steam Deck OLED at 249 Hz with under 2 ms jitter over USB-C and 221 to 238 Hz with under 8 ms jitter over Wi-Fi, with zero lost reports).

## Transports

| Link | PC sees | Requirements |
| --- | --- | --- |
| Network (Wi-Fi, Ethernet, localhost) | Wired controller (`28de:1302`) via `vhci_hcd` | `deckpad attach` on the PC and paired Ed25519 keys (TCP 3240, libsodium) |
| USB-C cable | Wired controller (`28de:1302`) via FunctionFS gadget | Deck BIOS *USB Dual Role Device* set to *DRD* (disables USB drive boot) |
| Bluetooth | Bluetooth controller (`28de:1303`, report `0x45`) | Standard Bluetooth pairing; claims the Deck's BlueZ HID input channels while enabled |

## NixOS setup

```nix
inputs.deckpad = {
  url = "github:schiffy-gaming/deckpad";
  inputs.nixpkgs.follows = "nixpkgs";
  inputs.btrc.follows = "btrc";
};
imports = [ inputs.deckpad.nixosModules.default ];

# On the Steam Deck:
services.deckpad = {
  enable = true;
  role = "controller";
  user = "me";
  usb = true;        # requires BIOS DRD setting
  bluetooth = true;  # disables local BlueZ input devices while active
  tray = true;       # adds Plasma system tray toggle
  trustedKeys = [ "ssh-ed25519 AAAA... pc" ];
};
networking.firewall.allowedTCPPorts = [ 3240 ];

# On the PC:
services.deckpad = {
  enable = true;
  user = "me";
  controller = "steamdeck.local";
  trustedKeys = [ "ssh-ed25519 AAAA... steamdeck" ];
};
```

Run `deckpad key` on each machine to print its public key line, or pair interactively during a two-minute pairing window (`deckpad pairing` on the Deck, `sudo deckpad pair steamdeck.local` on the PC). `services.deckpad.statePaths` exposes `/var/lib/deckpad` for impermanent roots, and `packages.<system>.artwork` provides Steam shortcut icons and banners for `deckpad-toggle`.

## Using it

Start the service on the Deck from the Deck Pad Steam shortcut (Game Mode) or Plasma tray. The Deck keeps its own controls until a PC attaches, and reclaims them when the host disconnects, the service stops, or you hold `⋯` for two seconds.

While attached, `deckpad-screen` blacks out the Deck display at lowest brightness and restores the prior brightness on exit, a virtual pointer nudge keeps the Deck awake only while controls are moving, and a patched Jovian `vpower` suppresses USB-C slow-charger warnings. With Steam closed, the emulated controller provides mouse and keyboard bindings (right trackpad moves/clicks, left trackpad scrolls, L2 right-clicks, A/B send Enter/Escape, X/Y send Space/Tab, D-pad sends arrows); Steam and SDL can suspend them via lizard mode.

```sh
deckpad status                 # active links, attached host, pairing window, trusted keys
deckpad pairing [SECONDS|off]  # open or close the pairing window (default 120 s)
deckpad pair HOST              # pair a PC with the Deck over the network
deckpad attach HOST [--watch]  # attach the paired controller via vhci_hcd
deckpad key                    # print this machine's public key line
deckpad trust KEYLINE          # trust a host key directly
deckpad forget FINGERPRINT     # revoke a trusted host
deckpad release                # return the pad and USB port after a crash
deckpad check [SECONDS]        # Deck: verify pad rate and available links
deckpad measure [SECONDS]      # PC: verify attached report rate, jitter, and loss
```

## Platform and security notes

- Linux only (`x86_64-linux` and `aarch64-linux`). Links libc, libsodium, libdbus, and libX11 (for `deckpad-screen`).
- Non-Steam Proton games on the PC ignore Steam's virtual gamepad unless `PROTON_NO_STEAMINPUT=0` is set.
- Steam's hardware updater will not offer firmware to the emulated controller, and host writes never reach the Deck's real firmware.
- The network transport (SIGMA-I over libsodium) has not been audited.

## Testing

```sh
btrc-build task testkit   # link btrc's testkit at tests/testkit for local builds
btrc-build task lint      # nix flake check --no-build
btrc-build task unit      # unit suite, loopback host test, tray, and virtual-display screen test
btrc-build task vm        # KVM NixOS guests testing vhci_hcd, USB gadget, Bluetooth, FakeDeck, and SDL
```

On real hardware, verify as root with `deckpad check 5` on the Deck and `deckpad measure 10` on the PC. Planned work and hardware checks are tracked in [GitHub issues](https://github.com/schiffy-gaming/deckpad/issues).
