![RimCrow](./assets/hero.svg)

### [**⬇ RimCrow (v3.1.4) Standalone Distribution Notes (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# RimCrow — Campaign Save Manager & Hotkey Suite (v3.1.4 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **RimCrow** (`v3.1.4`).

> **⬇ Official Release Package (`v3.1.4`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `RimCrow` download portal (`rimcrow-win64-v3.1.4-x64.zip`).

---

## Configuration & Save Modules (`RimCrow` v3.1.4)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./presets/` |

---

## Default Configuration Profile (`./presets/rimcrow_win64.json`)

```json
{
  "package": "rimcrow-win64",
  "target": "RimCrow",
  "version": "v3.1.4",
  "build_salt": "0x23B663",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
rimcrow-win64/
├── presets/
│   └── rimcrow_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── rimcrow_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `rimcrow-win64-v3.1.4-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./presets/` and source bindings in `./src/`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `RimCrow` (`rimcrow-win64`) |
| **Version** | `v3.1.4` (Build `0x23B663`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `rimcrow-win64-v3.1.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `8799726524bfeca72d361a4b...` |
| **License** | `MIT` |

---

## Live Dashboard Preview (`v3.1.4`)

![RimCrow Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`rimcrow` · `rimcrow trainer` · `rimcrow v3.1.4` · `rimcrow windows 11` · `rimcrow x64` · `rimcrow download` · `rimcrow github` · `rimcrow 2026` · `rimcrow portable` · `rimcrow setup` · `rimcrow config` · `rimcrow release`
