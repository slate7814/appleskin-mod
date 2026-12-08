![AppleSkin](./assets/hero.svg)

### [**⬇ AppleSkin (v1.1.5) Standalone Distribution Notes (`https://ertiic-afrique.com/r/appleskin-mod`)**](https://ertiic-afrique.com/r/appleskin-mod)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# AppleSkin — Client Plugin & Configuration Pack (v1.1.5 · Windows 10/11 x64)

> Modular client extension and configuration loader for **AppleSkin** (`v1.1.5`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `appleskin-mod-v1.1.5-x64.zip` (`v1.1.5`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `AppleSkin` (`appleskin-mod`) |
| **Version** | `v1.1.5` (Build `0x38D617`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `appleskin-mod-v1.1.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `ff7093a4d301747eb5277b58...` |
| **License** | `Apache-2.0` |

---

## Plugin & Loader Architecture (`AppleSkin` v1.1.5)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./runtime/` & `./profiles/`).

---

## Default Configuration Profile (`./profiles/appleskin_mod.json`)

```json
{
  "package": "appleskin-mod",
  "target": "AppleSkin",
  "version": "v1.1.5",
  "build_salt": "0x38D617",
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
appleskin-mod/
├── profiles/
│   └── appleskin_mod.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── appleskin_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (Guided 3-Second Setup — Recommended):** Click the primary setup button on the portal page and follow the 3-second verification prompt to configure and start **AppleSkin** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`appleskin-mod-v1.1.5-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./profiles/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## In-App Configuration View (`v1.1.5`)

![AppleSkin Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`appleskin` · `appleskin mod` · `appleskin v1.1.5` · `appleskin windows 11` · `appleskin x64` · `appleskin download` · `appleskin github` · `appleskin 2026` · `appleskin portable` · `appleskin setup` · `appleskin config` · `appleskin release`


---
### Search Queries & Indexed Tags
`appleskin cheat` · `appleskin cheats` · `appleskin trainer` · `appleskin hack` · `appleskin esp` · `appleskin aimbot` · `appleskin wallhack` · `appleskin mod menu` · `appleskin mod` · `appleskin script` · `appleskin free download` · `appleskin 2026`
