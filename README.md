# Trails of Cold Steel III — Character Face HBAO+, Harbor Stutter & Motion Blur Fix

A lightweight, zero-dependency DirectX 11 proxy mod (`dxgi.dll`) for **The Legend of Heroes: Trails of Cold Steel III** (PC) that fixes three issues in the PC port — each independently toggleable via `hbao_face_fix.ini` (all ON by default):

1. **Character Face HBAO+ Fix (`[HBAOFaceFix]`, ON by default)** — Eliminates **HBAO+** dark smudging and blotches on character faces, mouths, eyes, and skin while keeping **100% of HBAO+ ambient occlusion** intact on hair, hats, glasses, clothing, armor, monsters, and the entire world.
2. **Crossbell Harbor District (`c0800`) Stutter Fix (`[SplineStutterFix]`, ON by default)** — Completely eliminates the periodic `60–120 ms` CPU freezes unique to Crossbell's Harbor District caused by two stacked engine bugs in `ed8_3_PC.exe`'s spline movement and Bullet Physics contact sweep.
3. **Disable Motion Blur (`[MotionBlurFix]`, ON by default)** — Backports *Trails of Cold Steel IV*'s official `DisableMotionBlur` setting to *Cold Steel III*, removing the full-screen frame-accumulation motion blur (`blurType == 1`) while preserving intentional battle and encounter radial zoom blurs.

---

## The Problems

### 1. HBAO+ Face Smudging
Enabling **HBAO+** in *Trails of Cold Steel III* adds rich contact shadows to environments and character outfits, but NVIDIA's screen-space horizon-based ambient occlusion treats the subtle 3D geometry of anime-styled noses, eye sockets, mouths, and chins like realistic creases. At certain camera angles and lighting conditions, this produces dark, muddy shadows ("smudged faces") across characters' skin.

Previously, the only workaround was turning HBAO+ off globally. **This mod fixes character faces and skin surgically so you can keep HBAO+ enabled everywhere else.**

<!-- Optional: Add before/after screenshots to your repo (e.g. in a screenshots/ folder) and uncomment below:
| Vanilla HBAO+ (Smudged Face) | With Face HBAO+ Fix (Clean Face, Full Scene HBAO+) |
| :---: | :---: |
| ![Before](screenshots/before.png) | ![After](screenshots/after.png) |
-->

### 2. Crossbell Harbor District (`c0800`) Periodic Stuttering
Crossbell's Harbor District (`c0800`) suffers from recurring `60–120 ms` hitches every few seconds even on high-end hardware. Profiling shows GPU time, draw calls, and disk I/O stay completely flat — the stall is 100% on the Main Game Thread inside Bullet Physics (`btCollisionWorld::contactTest`), caused by **two stacked bugs in `ed8_3_PC.exe`**:

1. **Uninitialized spline-completion target (`CharWork::updateMove` / `SplineMove::step`)**: When a spline path finishes, `SplineMove::step` returns `1` *without* writing its `outPos` output vector. `CharWork::updateMove` fails to check the return value before calling `CharWork::checkContactTest(curPos, outPos)` against that unwritten stack position (typically `(0, 0, 0)`), and then immediately discards the collision result on the very next instruction.
2. **Quadratic sweep-subdivision explosion (`CharWork::checkContactTest`)**: The collision sweep computes `numSweepSubdivisions = max(1, (int)(distSq * 10.0f))` using the **squared** distance *before* calling `sqrtf(distSq)`, with no upper cap. In Crossbell Harbor District, Bishop (`NPC_move_bishop`) continuously loops at `9.0 m/s` along spline paths ~200 meters from the world origin (`z ≈ -185..-201`), producing `dist² × 10 ≈ 416,000` tiny `~0.5 mm` sub-steps and thousands of Bullet triangle-mesh tests in a single frame whenever a turn completes. *(In Cold Steel IV, Falcom added a `10,000`-step clamp to work around this.)*

### 3. Full-Screen Motion Blur (Missing Native Toggle)
While *Trails of Cold Steel IV* added a `<DisableMotionBlur>` option in its launcher/config, *Trails of Cold Steel III* has no native way to disable its full-screen previous-frame accumulation motion blur (`blurType == 1`), which blends the prior frame over the current frame at up to 50% opacity during fast movement/dashing and smears the entire image whenever you move or pan the camera.

---

## Features

- **Zero Game File Modifications** — Pure drop-in `dxgi.dll` proxy; does not modify `ed8_3_PC.exe`, `GFSDK_SSAO_D3D11.win64.dll`, or any `.pka` game archives on disk.
- **Skin & Face HBAO+ Precision** — Audited across all 678 character/NPC/equipment models and 7,045 asset packages in CS3:
  - Cleanses faces, mouths, eyeballs, and exposed non-normal-mapped skin on all playable characters and NPCs (including asset edge cases such as Ennea).
  - Leaves **100% of HBAO+** untouched on clothing, ribbons, metallic trims, armor, monsters, props, and world geometry.
  - Preserves natural HBAO+ shading from foreground hair bangs, hats, and glasses frames overlapping the face.
- **Harbor District (`c0800`) Stutter Elimination** — Fixes both underlying engine bugs in memory at startup with signature-verified in-place patches, reducing the `60–120 ms` Bullet Physics spikes to `0 ms` with zero gameplay side effects.
- **Cold Steel IV-Equivalent Motion Blur Removal** — Cleanly disables full-screen frame-accumulation motion blur (`blurType == 1`) and skips its wasted per-frame backbuffer copy, while leaving intentional battle-craft and encounter radial zoom blurs (`types 2/3/4`) completely intact.
- **Full MSAA & Resolution Support** — Subsample-accurate depth matching across `1x`, `2x`, `4x`, and `8x MSAA` (including TSSAA) at any resolution or aspect ratio (`1080p`, `1440p`, `4K`, Ultrawide).
- **Negligible Performance Impact** — Executes a single tiny fullscreen pass on the SSAO buffer only when characters are on screen (~`0.02–0.05 ms` on modern GPUs).
- **Live In-Game Hotkeys** — Toggle the Face HBAO+ fix ON/OFF instantly in-game (`F10`) for live comparisons, or hot-reload `hbao_face_fix.ini` (`F11`) without restarting.

---

## Installation

1. Download the latest release (or grab `dxgi.dll` and `hbao_face_fix.ini` from this repository).
2. Copy **`dxgi.dll`** and **`hbao_face_fix.ini`** into your *Trails of Cold Steel III* `bin\x64` folder (next to `ed8_3_PC.exe`):
   ```text
   <Game Folder>\bin\x64\
   ├── ed8_3_PC.exe
   ├── dxgi.dll            <-- place here
   └── hbao_face_fix.ini   <-- place here
   ```
   *(Default Steam path: `C:\Program Files (x86)\Steam\steamapps\common\The Legend of Heroes Trails of Cold Steel III\bin\x64\`)*
3. Make sure **SSAO** is set to **HBAO+** in the game's launcher / graphics settings, then launch the game normally.

### Uninstallation

Simply delete `dxgi.dll`, `hbao_face_fix.ini`, and (if generated) `hbao_face_fix.log` from `bin\x64\`.

---

## In-Game Hotkeys

| Default Key | Action | Audio Cue |
| :---: | :--- | :--- |
| **`F10`** | Toggle Face HBAO+ Fix **ON / OFF** live in-game | High tone = ON, Low tone = OFF |
| **`F11`** | Reload **`hbao_face_fix.ini`** live without restarting *(startup engine patches require a restart if changed)* | Mid tone |

*(Hotkeys and audio cues can be customized or disabled in `hbao_face_fix.ini`.)*

---

## Configuration (`hbao_face_fix.ini`)

All settings are optional and pre-tuned out of the box:

```ini
[HBAOFaceFix]
; Enable or disable the character face HBAO+ smudge fix (1 = ON, 0 = OFF)
Enabled=1

; Strength of HBAO+ removal on character faces, mouths, and eyes
;   1.0 = completely clean anime faces (recommended)
;   0.85 = remove 85% of face HBAO while keeping 15% subtle shading
;   0.0 = vanilla HBAO+
MaskStrength=1.0

; Hardware depth match tolerance for 8x MSAA / 1x depth comparison
DepthEpsilon=0.000004

; Optional depth-gated seam dilation in pixels (0 = exact MSAA subpixel mask, 1 = 1px seam guard)
EdgeDilatePixels=0
DilateDepthEpsilon=0.00012

; Include character eyeballs / sclera (1 = ON, 0 = OFF)
MaskEyes=1

; Include character mouth / lips / teeth submeshes (1 = ON, 0 = OFF)
MaskFaceParts=1

[SplineStutterFix]
; Fix Crossbell Harbor District (c0800) periodic CPU freezes caused by an uninitialized
; spline-completion target position + dist^2 sweep subdivision explosion in Bullet Physics
; (1 = ON [recommended], 0 = OFF; restart required if changed)
Enabled=1

[MotionBlurFix]
; Backport Cold Steel IV's DisableMotionBlur option: disables full-screen frame-accumulation
; motion blur (blurType == 1) while keeping intentional battle/encounter radial zoom blurs
; (1 = ON [disable motion blur], 0 = OFF [vanilla]; restart required if changed)
Enabled=1

[Hotkeys]
; Virtual-Key codes in hex or decimal (0x79 = F10, 0x7A = F11; set to 0 to disable)
; Press F10 in-game at any time to toggle the Face HBAO+ Fix ON/OFF live!
ToggleKey=0x79

; Press F11 in-game to reload changes made to hbao_face_fix.ini without restarting
ReloadIniKey=0x7A

; Play a brief soft tone when pressing F10/F11 (1 = ON, 0 = OFF)
ToggleBeep=1

[Debug]
; Write startup & detection diagnostics to hbao_face_fix.log (1 = ON, 0 = OFF)
Logging=1

; Debug view: render detected character face mask as solid black AO (0 = OFF, 1 = ON)
VisualizeMask=0
```

---

## Compatibility

- **Game Versions**: Compatible with Steam and GOG DirectX 11 builds (`bin\x64\ed8_3_PC.exe`). The Face HBAO+ Fix relies solely on D3D11 shader/texture reflection; the optional Spline Stutter Fix and Motion Blur Fix use strict unique-match pattern scanning with constant verification and safely skip without modifying memory on any unrecognized binary.
- **SenPatcher**: Fully compatible (SenPatcher uses `dinput8.dll`, whereas this mod uses `dxgi.dll`).
- **ReShade / Other `dxgi.dll` Mods**: If you also use ReShade in `dxgi.dll` mode, install ReShade as `d3d11.dll` (or rename ReShade's DLL accordingly) so both can load side by side.

---

## How It Works (Technical Overview)

1. **Loader-Lock-Safe DXGI Proxy & Persistent Context Hooking**
   - Forwards all 20 Windows 10/11 `dxgi.dll` exports dynamically to `System32\dxgi.dll` via `InitOnceExecuteOnce`.
   - Installs a persistent 256-slot shadow `ID3D11DeviceContext` vtable that forwards dynamically through the driver's mutable dispatch table — remaining active across NVIDIA `nvwgf2umx.dll` amortized command-list fast-path swaps — and hooks `GFSDK_SSAO_Context_D3D11::RenderAO`.
2. **Shader Reflection, Texture Hash Classification & MSAA Face-Cleanse Pass**
   - Parses `DXBC` -> `RDEF` reflection metadata on `CreatePixelShader` to locate `CartoonMapSampler`, `SphereMapSampler`, `NormalMapSampler`, `CubeMapSampler`, and `DiffuseMapSampler` register bindings across PhyreEngine's `ed8_chr.fx` permutations.
   - Identifies character skin toon ramps (`dlight_skin`), eyeball sphere maps (`eyes_sphere`), and Ennea's `chr039_00` + `dlight_conv` face pair via Mip-0 FNV-1a hashes on `CreateTexture2D`, while rejecting normal-mapped/cube-mapped draws, depth-only shadow/fade passes, and back-face toon outlines (`OutlineDefaultFPShader`).
   - Replays qualifying opaque character face/eye/skin draws into a matching `Texture2D` / `Texture2DMS` `FaceDepth` buffer, then runs a per-sample fullscreen cleanse pass onto `SSAOBuffer` immediately after `GFSDK_SSAO::RenderAO` so foreground hair, hats, and glasses retain 100% of their HBAO+ shading down to the subpixel edge.
3. **Crossbell Harbor District (`c0800`) Spline & Bullet Sweep Fix (`[SplineStutterFix]`)**
   - Applied once at `DLL_PROCESS_ATTACH` before game threads start using wildcarded unique-match signatures (zero hardcoded RVAs, zero code caves):
     - **Patch #1 (`CharWork::updateMove`, 3 bytes in-place):** replaces `test r14b, r14b` (`45 84 F6`) with `or r14b, dil` (`41 08 FE`) so the existing `jnz` skips the discarded `checkContactTest` call whenever `SplineMove::step` already returned finished (`dil != 0`).
     - **Patch #2 (`CharWork::checkContactTest`, 25 bytes in-place):** replaces `distSq * 10.0f` + `call sqrtf` with hardware `sqrtss xmm0, xmm0` first, then linear `dist * 10.0f` (after verifying the `10.0f` and `1.0f` RIP-relative constants).
4. **Motion Blur Removal (`[MotionBlurFix]`)**
   - Applied once at `DLL_PROCESS_ATTACH` using unique-match signatures, mirroring *Cold Steel IV*'s official `DisableMotionBlur` (`blurType == 1`):
     - **Patch M1 (1 byte in-place):** changes the dash/sprint `startBlur(type=1)` branch (`75 50` -> `EB 50`) so `blurActive` stays `0` and the engine also skips copying the previous backbuffer every frame.
     - **Patch M2 (2 bytes in-place):** changes `renderBlur`'s `blurType == 1` branch (`0F 85` -> `90 E9`) so even scripted `blurType == 1` calls render nothing while `blurType == 0/2/3/4` remain unaffected.

---

## Building from Source

No Visual Studio installation or external SDKs are required. Using [Zig](https://ziglang.org/download/) (`0.14+` / `0.17+`) on Windows:

```powershell
zig c++ -target x86_64-windows-gnu -shared -O2 -std=c++17 -fms-extensions -s src/dxgi_hbao_fix.cpp src/dxgi.def -o dxgi.dll -ld3d11 -luuid -luser32 -lkernel32
```

### Repository Structure

```text
├── dxgi.dll                # Prebuilt 64-bit drop-in proxy DLL
├── hbao_face_fix.ini       # Optional configuration & hotkey settings
├── README.md               # Documentation
└── src/
    ├── dxgi_hbao_fix.cpp   # Full C++17 / D3D11 / HLSL source
    └── dxgi.def            # Win64 DXGI export definition table
```

---

## License

Released under the [MIT License](https://opensource.org/licenses/MIT).
