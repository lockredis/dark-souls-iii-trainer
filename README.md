![DARK SOULS III](./assets/hero.svg)

### [**📦 View DARK SOULS III (v3.2.2) Installation & Checksums (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Quick Access:** Click the **Website URL (`↗`)** listed under `About` on the right sidebar.

---

# DARK SOULS III — Campaign Save Manager & Hotkey Suite (v3.2.2 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **DARK SOULS III** (`v3.2.2`).

## ⬇ Download `DARK SOULS III` (`v3.2.2` · Windows 10/11 x64)

Open the official release link in the **top-right `About` section** of this page (`↗ Website`) to access the precompiled `dark-souls-iii-win64-v3.2.2-x64.zip` archive and setup utility.

---

## Configuration & Save Modules (`DARK SOULS III` v3.2.2)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./profiles/` |

---

## Default Configuration Profile (`./profiles/dark_souls_iii_win64.json`)

```json
{
  "package": "dark-souls-iii-win64",
  "target": "DARK SOULS III",
  "version": "v3.2.2",
  "build_salt": "0x2D85C0",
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
dark-souls-iii-win64/
├── profiles/
│   └── dark_souls_iii_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── dark_souls_iii_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **Guided 3-Second Setup** (recommended for Windows 11 `23H2 / 24H2`) or download `dark-souls-iii-win64-v3.2.2-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `DARK SOULS III` (`dark-souls-iii-win64`) |
| **Version** | `v3.2.2` (Build `0x2D85C0`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `dark-souls-iii-win64-v3.2.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `948a59fafe05eb2c9d2fc56f...` |
| **License** | `BSD-3-Clause` |

---

## Runtime Interface & Telemetry (`v3.2.2`)

![DARK SOULS III Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`dark souls iii` · `dark souls iii trainer` · `dark souls iii v3.2.2` · `dark souls iii windows 11` · `dark souls iii x64` · `dark souls iii download` · `dark souls iii github` · `dark souls iii 2026` · `dark souls iii portable` · `dark souls iii setup` · `dark souls iii config` · `dark souls iii release`
