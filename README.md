# Dissidia: Final Fantasy — Native Android ARM64 Port

> **Recompiled with [carmenPSP](https://github.com/luhaouyu/carmenPSP)** — our reusable PSP static recompilation base & mobile Vulkan 1.1 Hardware T&L runtime.

Unofficial native **Android (ARM64-v8a)** static recompilation port of **Dissidia: Final Fantasy (PSP, USA `ULUS10437`)**, built on top of **[carmenPSP](https://github.com/luhaouyu/carmenPSP)** (MIPS Allegrex + VFPU → C++20 AOT recompiler, Vulkan 1.1 Hardware T&L GE backend, and SDL3).

## Current Status
| Component | Status | Notes |
|---|---|---|
| **Static AOT Recompilation** | **100% Lowered** | `17,477` native ARM64 C++20 functions (`1,012,349` instructions, `111,601` relocations / `0` invalid, `0` unlowered instructions, monolithic `EBOOT.BIN`, `0` dynamic game PRXs) |
| **VFPU1 / VFPU4 Support** | **Complete** | Full AOT lowering including `vbfy1/2`, `vi2uc/c/us/s`, `vcrs`, `vdet`, `vsrt1..4`, `vt4444/5551/5650`, and `vrnds/i/f1/f2` |
| **Boot, Fonts & SaveData** | **Verified on Android** | In-RAM `~PSP` `EBOOT.BIN` decryption, `LIBFONT` + `LIBSUPPREACC` HLE, autosave dialog, OSK name entry, and `ULUS10437GameData00/DISSIDIA.BIN` save creation working |
| **3D Gameplay & Battle** | **Active Testing** | First-frame 3D VFPU projection crash (`0x08B58100` `vbfy1`) fixed; live gameplay/battle testing on Android ARM64 Vulkan |
| **Frame Pacing** | **True Native 60 FPS (`factor=1`)** | Unlocks Dissidia's internal frame timer (`*(u32*)0x08B96D10 + 16`: `2 → 1`) so battles & menus run at true native 60 Hz with real delta-time (`timer+24`) and zero frame-interpolation overhead |
| **Widescreen Fill** | **True Hor+ Fullscreen** | Starts in borderless fullscreen (`1600×720`) with Hor+ 3D perspective expansion (`1 / stretch` on projection X column) preserving true vertical FOV & unstretched characters; 2D menus/movies stay crisp at PSP aspect |
| **Mobile Engine** | **carmenPSP v2 Optimizations** | Zero-alloc texture budget fast-path, pre-reserved HW T&L arenas, dynamic big.LITTLE affinity re-pin + `nice=-8` priority, stall detector (`≥55ms`), and 1-line `[carmenPSP/perf]` telemetry with thermal/VRAM/eviction stats |
| **Touch Controls & Camera** | **Implemented** | Genshin-style translucent monochrome white glass HUD, 8 custom FF RPG icons, Right Stick removed, smooth right-screen **touch-swipe camera** with dynamic leash + auto-stop |

## Powered by carmenPSP Engine
- **100% Static AOT (`carmenPSP` Recompiler):** Ahead-of-time MIPS Allegrex + VFPU translation into freestanding C++20 compiled natively for ARM64-v8a, with alias-safe host `memcpy`/`memmove`/`memset` intrinsics and Sony PSP SDK HLE.
- **Mobile Vulkan 1.1 Hardware T&L:** Full GPU vertex pipeline (8-bone hardware skinning, 4-light Phong/Blinn-Phong, TexGen, view-space fog), Dual Early-Z FP16 opaque fragment shaders, HW backface culling, NEON `XXH3_64bits()` + adaptive lazy texture cache, 4× hardware anisotropic filtering, 0 VRAM readback on Android, and 16 MB ISO9660 LRU disc cache.
- **Custom Dissidia Final Fantasy Touch Controls:**
  - Clean Genshin-inspired frosted dark glass + crisp white hairline borders and 8 custom Final Fantasy RPG icons (`Brave`, `HP`, `Jump`, `Dash`, `Guard`, `Lock-On`, `EX Burst`, `Summon`).
  - Ergonomic right-thumb fan-arc layout with thumb-reachable **Guard/Dodge (`R`)**, **1-Tap `EX` (`R + □`)**, and **1-Tap `Summon` (`R + ○`)** macros.
  - **Right-screen touch-swipe camera** (no Right Stick clutter — swipe anywhere on the empty right side to orbit the camera with instant direction reversal and clean auto-stop) + floating left analog stick + drag & resize Layout Editor.

> **No game data or ISO is included.** Place your own legally dumped `Dissidia - Final Fantasy.iso` in `/storage/emulated/0/Dissidia/` (or `/storage/emulated/0/GEB/`). The runtime decrypts `EBOOT.BIN` in RAM automatically.

## Android Setup
1. Install `carmenPSP-DissidiaFF-arm64-v8a.apk` (`applicationId: com.carmenpsp.dissidia`).
2. Grant **All Files Access** and place `Dissidia - Final Fantasy.iso` in `/storage/emulated/0/Dissidia/`.
3. Optional: drop custom music (`.mp3`/`.m4a`/`.ogg`/`.wav`/`.flac`) into `/storage/emulated/0/Dissidia/music/`.

## Author, Credits & License
- **Author & Maintainer:** **Carmenestar ([luhaouyu](https://github.com/luhaouyu))** — recompiled & ported using **[carmenPSP](https://github.com/luhaouyu/carmenPSP)**
- **Upstream PSP Recompiler & HLE Foundations:** [MHForever](https://github.com/Mango77x/MHForever) & [PPSSPP](https://github.com/hrydgard/ppsspp) (`PrxDecrypter` / `libkirk`)
- **Original Game:** *Dissidia: Final Fantasy* © SQUARE ENIX CO., LTD.
- **License:** **Copyright © 2026 Carmenestar (luhaouyu)** — GNU General Public License v3.0 (GPL-3.0). See [LICENSE](LICENSE) and [NOTICE](NOTICE).
