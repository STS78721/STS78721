# Hi there, I'm STS78721 👋
### Lead Systems & Graphics Programmer | Pure-Rust Static Recompilation & Vulkan 1.3/1.4 Architecture

[![Rust](https://img.shields.io/badge/Toolchain-Pure%20Rust-DEA584?style=for-the-badge&logo=rust&logoColor=black)](https://github.com/STS78721)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%2F%20Steam%20Deck-0078D6?style=for-the-badge)](https://github.com/STS78721)
[![Vulkan](https://img.shields.io/badge/Vulkan-1.3%20%2F%201.4%20Fast--Path-AC162C?style=for-the-badge&logo=vulkan&logoColor=white)](https://www.vulkan.org/)
[![NVIDIA](https://img.shields.io/badge/NVIDIA-DLSS%20%7C%20DLSS--NR%20%7C%20MFG%20%7C%20Reflex-76b900?style=for-the-badge&logo=nvidia&logoColor=white)](https://developer.nvidia.com/)

Welcome! I build **ahead-of-time (AOT) static game recompilations**, **Pure-Rust ARM64 lifters & offline Ampere/Maxwell SM86-to-SPIR-V SSA shader compilers**, **native Vulkan 1.4 / 1.3 NVN & NVN 2 backends** (`hostImageCopy`, `maintenance5/6`, `indexTypeUint8`), **neural rendering pipelines (DLSS-NR, DLSS 4.5, Multi-Frame Generation 2×–6×)**, and **native Windows Setup Wizards & Linux/Steam Deck AppImages** — zero emulation, zero game files included.

---

## ⚡ SteelTemple Pure-Rust Static Recompilation Portfolio

Every release below runs natively from the player's own legally dumped copy, featuring custom themed **F1 menus**, **SteelTemple launchers**, **native MSVC Setup Wizards**, **universal SSE4.2 (`x86-64-v2`) / auto-AVX2 (`x86-64-v3`) CPU builds**, and **zero Python / zero .NET** Pure-Rust toolchains (`st-recomp` + `st-sm86-spirv` SSA optimizer):

| Project | Target Title | Latest Release | Platforms | Highlights |
| :--- | :--- | :---: | :---: | :--- |
| **🏎️ [MKW-THWOMP](https://github.com/STS78721/MKW-THWOMP)** | *Mario Kart World* (Switch 2 — `1.0.0 / 1.8.0 / 1.9.0`) | **`0.4.0`** | Windows · Linux / Steam Deck | **Complete All-Vendor Upscaling, Frame Generation, Low Latency & Single-File `shader-cache.pack` (`TKSPACK1`)** overhaul: **NVIDIA DLSS 4/4.5** (`CNN / Transformer K / Transformer 2 M/L`), **AMD FSR 4.1.2 ML & 3.1.6** (FidelityFX SDK 2.4.0 + Linux/Steam Deck `ffx-vk-linux`), **Intel XeSS 2/3**, FSR 1.0/NIS/MAKO with unified 6-preset resolution hooks (`DLAA / Ultra Quality / Quality / Balanced / Performance / Ultra Performance`); **NVIDIA DLSS-G 2×–6×** (including cross-vendor SR + DLSS-G pairing), **AMD Native Vulkan FSR-FG 2×**, **Intel XeSS-FG 2×–4× + Intel XeLL**, and **THWOMP Optical-Flow FG** all fed Tier-1 native engine MVs, depth & HUD-less separation; **NVIDIA Reflex** (tear-free `FIFO` + OLED VRR-safe pacing), **AMD Anti-Lag 2**, opt-in **BYO-DLL DLSS 5 NR**, **Experimental Frame Warp**, **3-mode Fullscreen (`DWM-Safe` Borderless + Win11 virtual-display guard)**, **`0` Vulkan validation errors**, native **Linux / Steam Deck `x86_64.AppImage`**, **Vulkan 1.4 fast-path**, universal `x86-64-v2` runtime, and Pure-Rust offline SM86+SSA shader compiler. |
| **🎲 [SMPJ-DiceBreaker](https://github.com/STS78721/SMPJ-DiceBreaker)** | *Super Mario Party Jamboree – NS2 Edition + Jamboree TV* (`2.4.0`) | **`0.1.1`** | Windows · Linux / Steam Deck | **100% Pure-Rust** pipeline (`SMPJLauncher`, `st-recomp`, `st-sm86-spirv`, zero Python / zero `.NET`), **3 static NSOs + 110 dynamic `.nro` minigame/board modules**, zero-copy in-place **`.nup` & loose-folder RomFS + Jamboree TV Upgrade Pack (`AoC0001:`)** mounting (`TOTKRFS2`/`TOTKRFS3`), **native 720p–2160p (4K) Bezel Engine 14.3.0 3D rendering**, **full multi-vendor upscaling / FG / low-latency stack** (**DLSS 4.5 + DLSS-G 2×–6× + Reflex**, **FSR 4.1.2 ML & 3.1.6 + Native Vulkan FSR-FG + Anti-Lag 2**, **XeSS 2/3 + XeSS-FG + XeLL**, **Optical-Flow FG**, FSR 1.0/NIS/MAKO, opt-in Experimental Frame Warp), **4-player local multiplayer** with dynamic Switch controller style negotiation (Pro / Dual / Sideways Joy-Con), **Vulkan 1.4 fast-path**, universal `x86-64-v2` runtime, native Jamboree-themed MSVC Setup Wizard & **Linux / Steam Deck `x86_64.AppImage`** (Sniper `glibc 2.31` + FSR 4.1.2/3.1.6 bridge). |
| **📖 [YATMB](https://github.com/STS78721/YATMB)** | *Yoshi and the Mysterious Book* (Switch 2) | **`0.6.4`** | Windows · Linux / Steam Deck | **Native UE5 HDR10 (ST 2084 / Rec. 2020)** with live Peak / Paper White / UI Brightness sliders, **Native 6K (`6144×3456`) & 8K (`7680×4320`)** with VRAM-aware pool scaling, **Any-Aspect (`32:9` & `Window` Hor+/Vert+) + Edge-Docked HUD**, **Native Stereoscopic 3D** (Side-by-Side, Over/Under & LeiaSR glasses-free 3D with per-eye DLSS/FSR4/XeSS), **opt-in BYO-DLL DLSS 5 Neural Rendering**, **Tier 1 UE5 Hybrid Frame Generation** across **NVIDIA DLSS-G 2×–6× MFG**, **AMD Native Vulkan FSR-FG** (3-layer HUD protection), **Intel XeSS-FG 3.0 + XeLL**, and **Optical-Flow FG 2×–4×**, multi-vendor upscaling (**DLSS 4/4.5**, **FSR 4.1.2 ML & FSR 3.1.6** on Windows + Linux/Steam Deck, **XeSS 2/3**, FSR 1.0/NIS/MAKO), **4–6 GB VRAM guards**, **NVIDIA Reflex / AMD Anti-Lag 2**, direct in-place **`.nup` RomFS**, direct in-process Rayon prewarm & Zstd **`TKSPACK2` `shader-cache.pack`** (`5.5×` faster, `3.5×` smaller), Win11 **DWM-safe Borderless + virtual-display guard**, Vulkan 1.4 fast-path, universal `x86-64-v2` runtime, and 100% Pure-Rust SSA Wave32/64 shader compiler. |
| **🗡️ [SkywardTears](https://github.com/STS78721/SkywardTears)** | *Zelda: Tears of the Kingdom — NS2 Edition* | **`0.3.1`** | Windows · Linux / Steam Deck | **100% native spatial rendering & unified 6-preset temporal scaling** (`Native/DLAA`, `Ultra Quality 77%`, `Quality 67%`, `Balanced 59%`, `Performance 50%`, `Ultra Performance 33%`, duplicate `3D render scale` removed), **Pure-Rust zero-PowerShell self-updater**, **3-mode display & virtual-display DWM safety**, direct in-place **`.nup` RomFS (`TOTKRFS2`)**, **100% Pure-Rust Linux / Steam Deck AppImage** (Sniper `glibc 2.31`, FFmpeg H.264 cutscenes, AMD FSR 4.1.2/3.1.6 bridge), complete **all-vendor upscaling / FG / low-latency stack** (**DLSS 4/4.5 + DLSS-G 2×–6× + Reflex**, **FSR 4.1.2/3.1.6 + AMD Native Vulkan FSR FG + Anti-Lag 2**, **Intel XeSS 2 + XeSS-FG 3.0 + XeLL**, **Optical-Flow FG**, FSR 1.0/NIS/MAKO, opt-in Experimental Frame Warp), **100% offline prewarm (`54,289` shaders → `shader-cache.pack`)**, **OLED VRR flicker / bow-zoom / black-tile / red-inventory fixes**, automatic **Vulkan 1.4 fast-path**, and universal SSE4.2 (`x86-64-v2`) runtime. |
| **🍃 [WildWinds](https://github.com/STS78721/WildWinds)** | *Zelda: Breath of the Wild — NS2 Edition* | **`0.2.1`** | Windows · Linux / Steam Deck | **7 reversed BotW Switch 2 `v1.9.0` native resolution & live 3D scene-scale hooks** + automatic **`DynamicTextureAllocator` `460→716 MiB` 4K pool unlock** for true native `4K (3840×2160)` rendering in Hyrule, **100% native spatial rendering & unified 6-preset temporal scaling** (duplicate `3D render scale` removed), **Pure-Rust zero-PowerShell self-updater**, direct in-place **`.nup` RomFS (`TOTKRFS2`)**, **100% Pure-Rust Linux / Steam Deck AppImage** (Sniper `glibc 2.31`, FFmpeg H.264 cutscenes, AMD FSR 4.1.2/3.1.6 bridge), complete **all-vendor upscaling / FG / low-latency stack** (**DLSS 4/4.5 + DLSS-G 2×–6× + Reflex**, **FSR 4.1.2/3.1.6 + AMD Native Vulkan FSR FG + Anti-Lag 2**, **Intel XeSS 2 + XeSS-FG + XeLL**, **Optical-Flow FG**, FSR 1.0/NIS/MAKO, opt-in Experimental Frame Warp), **100% offline prewarm (`13,286` shaders + `aoc-1..3` → `shader-cache.pack`)**, **OLED VRR flicker / black-tile / red-inventory fixes**, automatic **Vulkan 1.4 fast-path**, universal SSE4.2 (`x86-64-v2`) runtime, and Sheikah Slate F1 menu. |
| **🍌 [dkb-BANANAS](https://github.com/STS78721/dkb-BANANAS)** | *Donkey Kong Bananza* (Switch 2) | **`0.3.0`** | Windows | Pure-Rust pipeline with custom DKB-themed F1 menu, fast offline SM86 shader compilation, high-FPS Vulkan rendering, and native launcher/updater. |
| **🛰️ [ORBIT](https://github.com/STS78721/ORBIT)** | *Orbitals* (Switch 2) | **`0.3.0`** | Windows | Pure-Rust SM86 pipeline, native launcher & auto-updater, 2-player local co-op, and custom themed F1 menu. |
| **🦊 [SUNHOUND](https://github.com/STS78721/SUNHOUND)** | *Star Fox* (Switch 2) | **`0.3.0`** | Windows | Pure-Rust SM86 pipeline, native launcher & auto-updater, high-FPS Vulkan rendering, and custom themed F1 menu. |
| **🌸 [SMBWONDERBLOOM](https://github.com/STS78721/SMBWONDERBLOOM)** | *Super Mario Bros. Wonder* | **`0.2.1`** | Windows | Native PC static recompilation with Vulkan 1.3 backend, themed F1 menu, and standalone installer. |
| **🛡️ [OOT-MASTERSWORD](https://github.com/STS78721/OOT-MASTERSWORD)** | *Zelda: Ocarina of Time* (Switch 2 — `1.1.3 / 1.1.1`) | **`0.3.0`** | Windows | Full **`1.1.3` & `1.1.1` support** (reads `.nup` in place), **Zero-Python Pure-Rust** `MasterSwordLauncher` + native Rust AVX2 cloth, occlusion, audio DSP & sync, **Vulkan 1.4 fast-path** (`maintenance5/6`, `pushDescriptor`, `indexTypeUint8`, auto 1.3 fallback), DLSS 4.5 + locked 2×–6× DLSS-G (3×+ MFG Reflex fix), FSR 4.1, XeSS 2.0, **7 MasterSword menu themes**, and native MSVC Setup Wizard. |
| **🏛️ [SteelTempleSanctum](https://github.com/STS78721/SteelTempleSanctum)** | Unified SteelTemple Hub & Launcher | **`1.2.6`** | Windows & Linux / Steam Deck | Centralized native launcher, 14-port library manager, AppImage & portable auto-updater across SteelTemple titles. |
| **🎾 [MTF-ShadowRacket](https://github.com/STS78721/MTF-ShadowRacket)** | *Mario Tennis Fever* (Switch 2 — `1.1.1`) | **`0.4.1`** | Windows · Linux / Steam Deck | **100% Pure-Rust** pipeline (`st-recomp` + `st-sm86-spirv`, zero Python / zero `.NET`), **Tier 1 Native Engine Motion Vectors + Real Reverse-Z Depth + Pre-HUD `HUDLessColor`** (crisp zero-wobble HUD & locked 2× FG across **DLSS-G 2×–6× MFG**, **AMD Native Vulkan FSR-FG 2×**, and **Intel XeSS-FG / MFG**), **Native 720p–4K (`3840×2160`) + true Temporal Upscaler Presets & custom Render Scale (`33%`–`150%`)** with float32-exact Camelot RT sizing, **all-court shadow & flicker fixes** (Cascade-0 clip-space remap + zero deferred-lighting flashes), **smooth 1440p VP9 cutscenes**, restored **PBR metallic cubemaps**, **16-invocation sun shadow cascades & 64-slice volumetric fog LUT**, **full multi-vendor upscaling** (**DLSS 4.5 / DLAA**, **FSR 4.1.2 ML & 3.1.6**, **XeSS 2/3**, FSR 1.0/NIS/MAKO), **Reflex / Anti-Lag 2 / Intel XeLL** (+ opt-in Experimental Frame Warp), tear-free `FIFO` V-Sync, **Vulkan 1.4 fast-path**, universal `x86-64-v2` runtime, native MSVC Setup Wizard & Linux/Steam Deck AppImage. |
| **🌌 [SlowSeparation](https://github.com/STS78721/SlowSeparation)** | *Fast Fusion* (Switch 2 — `1.4.0 / 1.0.0`) | **`0.3.0`** | Windows · Linux / Steam Deck | **100% Pure-Rust** pipeline (`st-recomp` + `st-sm86-spirv`, zero Python / zero `.NET`), **Tier 1 native NVN2 Hybrid Frame Generation** (**3.3–3.4× lower 4K GPU load** across **NVIDIA DLSS 4.5 + DLSS-G 2×–6× + Reflex**, **AMD FSR 4.1.2 / 3.1.6 + Native Vulkan AMD FSR-FG with 3-layer HUD protection + Anti-Lag 2**, **Intel XeSS 2 + XeSS-FG 3.0 + XeLL**, **Optical-Flow FG 2×–4×**, FSR 1.0/NIS/MAKO, opt-in Experimental Frame Warp), **OLED VRR flicker guards**, **native Linux / Steam Deck AppImage** (Sniper `glibc 2.31` + FSR 4.1.2/3.1.6 bridge), direct in-place **`.nup` RomFS (`TOTKRFS2`)**, **`shader-cache.pack`**, dual **`v1.4.0` + `v1.0.0`** support, **Vulkan 1.4 fast-path**, **66× faster track loads**, universal SSE4.2 runtime, and 4-player split-screen. |
| **🧭 [BYEGUIDE](https://github.com/STS78721/BYEGUIDE)** | *Nintendo Switch 2 Welcome Tour* | **`0.1.0`** | Windows | Native Switch 2 static recompilation with Vulkan 1.3 rendering and PC controls. |

---

## 🏆 Flagship Switch 1 Build: [TotK Recomp — SteelTemple Build](https://github.com/STS78721/totk-pc-recomp-SteelTempleBuild) (`Beta-6.3`)

A high-performance native PC port of *The Legend of Zelda: Tears of the Kingdom* engineered for native x86-64 execution with cutting-edge neural rendering and frame pacing:

<p align="center">
  <img src="https://raw.githubusercontent.com/STS78721/totk-pc-recomp-SteelTempleBuild/main/launcher/launcher_showcase.png" alt="SteelTemple Standalone Launcher" width="92%">
</p>

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ ● 240 FPS (Base 120)  1% 210  0.1% 185  4.2 ms                                         │
│ DLSS 4K  [FG 6x]  [NR Active · Preset B]  | 1080p -> 4K | Reflex Boost                 │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

* **🧠 Native Pre-SR Multipass Neural Rendering:** DLSS Neural Rendering (Preset B) evaluates directly at native render resolution before feeding reconstructed frames into DLSS Super Resolution (Preset M) for razor-sharp 4K output.
* **⚡ Blackwell RTX 50 Multi-Frame Generation (`2×`–`6×`) & NVIDIA Reflex (`VK_NV_low_latency2`):** Full 6-point latency marker loop with Boost clocks and shadow-cascade jitter isolation.
* **🎮 Standalone PC Launcher (`TotKLauncher.exe`):** 1-click Mod Manager + GameBanana browser, automatic 4K texture-pack heap expansion, Save Backup Vault, and dynamic 21:9 / 32:9 Ultrawide HUD patching.

---

## 🤝 Open-Source Contributions

* **[valentderah/totk-pc-recomp](https://github.com/valentderah/totk-pc-recomp) — NVIDIA Reflex Low Latency (`PR #638` & `PR #913`):** Authored the `VK_NV_low_latency2` integration and resolved environmental fire-propagation timing desync (v0.3.10).

---

## 🛠️ Technical Stack & Specialties

| Domain | Technologies & Architecture |
| :--- | :--- |
| **Core Languages** | **Rust** (AOT ARM64 lifter, SM86->SPIR-V compiler & SSA optimizer, RomFS/NUP packer, native launchers), **C / C++20**, ARM64 & x86-64 Assembly (`x86-64-v2` SSE4.2 + automatic `x86-64-v3` AVX2) |
| **Graphics & Shaders** | **Vulkan 1.4 / 1.3 Auto Fast-Path** (`hostImageCopy` uploads/readbacks, `maintenance5/6`, `indexTypeUint8`, `dynamicRenderingLocalRead`), Direct SPIR-V Binary Emission & SSA Optimization (`mem2reg`, CFG folding, DCE), NVN & NVN 2 Host Translation, Mesh Shaders, Sparse Residency |
| **Neural AI & Upscaling** | NVIDIA Streamline / NGX (DLSS 4.5, DLSS-NR Preset B, DLSS-G 2×–6×, Reflex), AMD FidelityFX (FSR 3.1 / 4, Anti-Lag 2), Intel XeSS 2.0+ (XMX/DP4a, XeFG, XeLL) |
| **Packaging & Portability** | Native MSVC `/MT` + `/GUARD:CF` Setup Wizards, Linux / Steam Deck `x86_64` Steam Runtime 3 (`sniper`) AppImages, reproducible in-place auto-updaters |

---

*All recompilation projects contain **zero game files, keys, or dumping tools** — users always supply their own legally dumped copies.*

