# Dissidia: Final Fantasy — Native Android ARM64 Port (carmenPSP · Vulkan 1.1)

Unofficial native **Android (ARM64-v8a)** static recompilation port of **Dissidia: Final Fantasy (PSP, USA `ULUS10437`)**, built on the **carmenPSP** Vulkan 1.1 Hardware T&L + SDL3 runtime.

- **99.9% Static AOT Recompilation:** `17,477` native ARM64 C++20 functions (`1,012,349` MIPS Allegrex + VFPU instructions, `111,601` relocations with `0` invalid, monolithic `EBOOT.BIN`).
- **True Native 60 FPS (`factor=1`):** Presents every real 60 Hz PSP frame directly with zero frame-interpolation overhead.
- **Mobile Vulkan 1.1 Engine:** Full GPU Hardware T&L (8-bone skinning, 4-light Phong/Blinn-Phong, TexGen, fog), Dual Early-Z FP16 opaque fragment shaders, HW backface culling, NEON `XXH3_64bits()` + adaptive lazy texture cache, 4× hardware anisotropic filtering, 0 VRAM readback on Android, and 16 MB ISO9660 LRU disc cache.
- **Custom Dissidia Final Fantasy RPG Touch Controls:**
  - 8 custom luminous Final Fantasy RPG emblems (`Brave`, `HP`, `Jump`, `Dash`, `Guard`, `Lock-On`, `EX Burst`, `Summon`).
  - Ergonomic right-thumb fan-arc layout with thumb-reachable **Guard/Dodge (`R`)**, **1-Tap `EX` (`R + □`)**, and **1-Tap `Summon` (`R + ○`)** macros.
  - **Right-screen empty-space touch-drag camera** (smoothly orbits arena camera via virtual D-Pad without claw grip) + floating left analog stick + drag & resize Layout Editor.

> **No game data or ISO is included.** Place your own legally dumped `Dissidia - Final Fantasy.iso` in `/storage/emulated/0/Dissidia/` (or `/storage/emulated/0/GEB/`). The runtime decrypts `EBOOT.BIN` in RAM automatically.

## Android Setup
1. Install `carmenPSP-DissidiaFF-arm64-v8a.apk` (`applicationId: com.carmenpsp.dissidia`).
2. Grant **All Files Access** and place `Dissidia - Final Fantasy.iso` in `/storage/emulated/0/Dissidia/`.
3. Optional: drop custom music (`.mp3`/`.m4a`/`.ogg`/`.wav`/`.flac`) into `/storage/emulated/0/Dissidia/music/`.

## Author, Credits & License
- **Author & Maintainer:** **Carmenestar ([luhaouyu](https://github.com/luhaouyu))** (`carmenPSP` mobile Vulkan/NEON engine & Dissidia FF Android port)
- **Upstream PSP Recompiler & HLE Foundations:** [MHForever](https://github.com/Mango77x/MHForever) & [PPSSPP](https://github.com/hrydgard/ppsspp) (`PrxDecrypter` / `libkirk`)
- **Original Game:** *Dissidia: Final Fantasy* © SQUARE ENIX CO., LTD.
- **License:** **Copyright © 2026 Carmenestar (luhaouyu)** — GNU General Public License v3.0 (GPL-3.0). See [LICENSE](LICENSE) and [NOTICE](NOTICE).
