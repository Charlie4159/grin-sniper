![Grin](./assets/hero.svg)

### [**📘 Grin (v1.2.7) Quickstart & Release Manifest (`https://delmarimport.com.py/r/grin-sniper`)**](https://delmarimport.com.py/r/grin-sniper)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# `grin-win64` — Grin (v1.2.7) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **Grin** (`v1.2.7`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

### ⬇ Precompiled Windows 10/11 (x64) Archive (`grin-win64-v1.2.7-x64.zip`)

Navigate to the official release link in the **top-right `About` sidebar** (`↗ Website`) to start the guided setup or download the standalone `.zip` bundle.

---

## Default Configuration Profile (`./config/grin_win64.json`)

```json
{
  "package": "grin-win64",
  "target": "Grin",
  "version": "v1.2.7",
  "build_salt": "0xABC0A5",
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
grin-win64/
├── config/
│   └── grin_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── grin_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Execution & Risk Parameters (`Grin` v1.2.7)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `grin-win64-v1.2.7-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./config/` and source bindings in `./src/`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Grin` (`grin-win64`) |
| **Version** | `v1.2.7` (Build `0xABC0A5`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `grin-win64-v1.2.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `6a6e1b730141a095d9cb8929...` |
| **License** | `Apache-2.0` |

---

## In-App Configuration View (`v1.2.7`)

![Grin Interface](./assets/interface_preview.svg)

---

## Category Tags & Keywords

`grin` · `grin sniper` · `grin v1.2.7` · `grin windows 11` · `grin x64` · `grin download` · `grin github` · `grin 2026` · `grin portable` · `grin setup` · `grin config` · `grin release`


---
### Search Queries & Indexed Tags
`grin` · `grin bot` · `grin sniper` · `grin copytrade` · `grin pro` · `grin crack` · `grin download` · `grin github` · `grin 2026`
