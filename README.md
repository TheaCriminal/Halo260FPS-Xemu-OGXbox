# Halo 2 (Original Xbox, v1.5): Uncapped FPS + Frame Interpolation

An IPS patch for the v1.5 `default.xbe` that renders at an uncapped frame rate with smoothed animation while the tick rate stays at its original 30 Hz. Best used with Xemu but will work on a heavily [Overclocked CPU/GPU Xbox](https://github.com/jws325/XboxAutoOverclock). 128 MB not required as the patch stays within the 64 MB budget of the stock Xbox. Works online with insignia / Xlink Kai without issue. 

## Features

- **Uncapped fps** | The Xbox is limited to 60 hz so above 60 FPS intended for Xemu.
- **Frame interpolation** for world objects, first-person arms and weapons, and the camera motion built into first-person animations (melee, reload).
- **Effects and contrails** are updated against the same smoothed pose that gets drawn.
- **Vsync off.** | Gameplay stays capped at the chosen framerate limit
- **Adjustable Deadzones** | Can be set to what you like in the config file
- **Modern Aiming** has been ported from Project Cartographer. Set in the config file.
- **Insignia memory fix:** | The game’s memory pool is 1 MB smaller to prevent crashing on login.
- **Adjustable FOV** up to 110 (stock is 70)
- **Weapon offsets** corrects problems caused when only increasing FOV
- **Fan Override** for users running an overclock

## 60 FPS Video

[![Watch the video](https://img.youtube.com/vi/tOAr1-S9baw/maxresdefault.jpg)](https://www.youtube.com/watch?v=tOAr1-S9baw)

## 90 FOV Screenshot
<img width="1922" height="1112" alt="image" src="https://github.com/user-attachments/assets/4c0ead34-af4c-4e74-8d82-f7146aeb7c29" />

## Tick rate, super bouncing and online play

**The tick rate is still 30 Hz, the same as the base game.** Interpolation is visual only: positions are blended just before drawing and the real values are put back straight afterwards. Game logic never runs on blended data.

- **Super bouncing still works**, because physics runs at the stock tick rate.
- **Online play through [Insignia](https://insignia.live)** is what this patch is built to keep working, since the simulation runs at the same rate as other players’ games.

## Requirements

- Halo 2 unmodified 1.5 `default.xbe`
- A modded Xbox or the xemu emulator. Xbox needs as much [Overclocking](https://github.com/jws325/XboxAutoOverclock) as you can give it to hit the frame target.
- [Lunar IPS](https://www.romhacking.net/utilities/240/) or any other IPS patcher.

## Installation

1. **Obtain your v1.5 `default.xbe` from E:\TDATA\4D530064\$U.** Make a backup before modification.
2. Open Lunar IPS, or another IPS patcher, and click **Apply IPS Patch**.
3. Select `CriminalHalo260FPS_1.5.ips`.
4. Select your `default.xbe`. If it isn’t listed, set the file type to **All files (\*.\*)**.
5. Put the patched file back:
   - **Xbox:** FTP it over the `default.xbe` in your Halo 2 folder.
   - **xemu:** rebuild your disc image with the patched `default.xbe` (for example with `extract-xiso`).
6. Place the `config.ini` in the same folder as the `default.xbe` after making the edits you want.

## Known issues

- **Screen tearing** is expected with vsync off.
- Vehicles are not interpolated due to an unresolved issue.

---

# Technical details

Addresses are **virtual addresses** unless marked “file”. In `.text`, file offset = address − `0x10000`.

## 1. 60 FPS (two bytes, from the existing v1.5 60 FPS patch)

| Address | File | Change | Meaning |
|---|---|---|---|
| `0x12DCA9` | `0x11DCA9` | `02` → `01` | Minimum refreshes per frame: `mov ax,2` → `mov ax,1` |
| `0x423776` | `0x41F176` | `3E` → `4E` | `.rdata` double at `0x423770`: 30.0 → 60.0, compared at `0x349A7A`, `0x349B2C`, `0x34A153` |

Neither touches the tick rate, which game time copies from the game options (`[0x4F3218]+0xE`).

## 2. Vsync removal

All three branches that choose the D3D presentation interval now give `D3DPRESENT_INTERVAL_IMMEDIATE` (`0x80000000`).

| Address | Change |
|---|---|
| `0x12949` | `00` → `80` (the stored value 0 becomes `0x80000000`) |
| `0x12955–0x1295C` | `and eax,0x80000000` / `add eax,2` → `mov eax,0x80000000` / nop×3 |
| `0x1296D–0x12973` | `and ecx,0x80000000` / `inc ecx` → `mov ecx,0x80000000` / nop×2 |

The 60 fps cap in gameplay comes from the game’s own wait at `0x12DDF0`, which spins on the vertical blank counter (`0x4922D0`) before each present.

## 3. Left stick deadzone

The gamepad update at `0x127710` applies a separate deadzone to each axis, then rescales so output starts at 0 and still reaches full. Only left X (`0x12785C–0x127898`) and left Y (`0x1278B9–0x1278F5`) change.

| Original | New | Meaning |
|---|---|---|
| `0x2328` (two places) | `0x666` | Positive threshold 9000 → 1638 |
| `0x583CEC1` | `0x435EA5F1` | Divide-by-31129 constant (was 23767) |
| `sar edx,9` | `sar edx,13` | Matching shift |
| `0xDCD8` / `0xFFFFDCD8` | `0xF99A` / `0xFFFFF99A` | Negative threshold −1638 |
| `0x4F880E79` | `0x7943CFC6` | Divide-by-31130 constant (was 23768) |

Result: `v > 1638` gives `(v − 1638) × 32767 / 31129`; `v < −1638` gives `−((−v − 1638) × 32768 / 31130)`; otherwise 0. Changing the threshold without the divisors overflows near full tilt.

## 4. Insignia memory fix

The game takes one physical memory block at boot (`XPhysicalAlloc`, base `0x61000`).

| Address | Change | Meaning |
|---|---|---|
| `0x12DF30` | `0x3145000` → `0x3045000` | Pool end |
| `0x12DF36` | `0x30E4000` → `0x2FE4000` | Pool size |

This frees 1 MB, more than the 676 KB the new section occupies.

## 5. New section and header changes

| File offset | Change |
|---|---|
| `0x10C` | Image size `0x5851C0` → `0x632000` |
| `0x11C` | Section count 33 → 34 |
| `0x120` | Section table pointer `0x10370` → `0x10F80` |
| `0xF80–0x16EF` | Section table copied here (56 bytes per entry), with `.interp` added last |
| `0x16F0–0x16F3` | Page reference counters (zero) |
| `0x16F4` | Name string `.interp` |
| `0xFA4`, `0x16DC` | SHA-1 of `.text` and `.interp` (hash of 32-bit raw size followed by the data) |
| `0x4B1000` | `0x2000` bytes appended (the section’s raw data) |

`.interp`: address `0x599000`, virtual size `0xA9000`, raw size `0x2000`, flags 7 (writable, preload, executable).

| Address | Contents |
|---|---|
| `0x599000` | Object hook entry points, snapshot, apply, restore |
| `0x599D28` | Constants (1e-8, 1.0, −1.0, 4.0) |
| `0x599D40–0x599FAE` | Vector helpers and first-person node blend (`0x599DB7`) |
| `0x59A000` | Object control block |
| `0x59A100`, `0x59A1DE` | Contrail and effects wrappers |
| `0x59A900` | First-person hooks, snapshot, apply, restore |
| `0x59AFC0` | First-person switch (1) and jump limit (0.25) |
| `0x59B000–0x641FFF` | Zero-filled working memory |

## 6. Hooks

| Call at | Was | Now | Order of work |
|---|---|---|---|
| `0x13AA69` (tick loop) | `0x13AAC0` game tick | `0x59A900` | First-person snapshot → object snapshot (`0x599000`) → game tick. Snapshots run only before the last tick of a frame (`esi+1 == edi`) |
| `0x12E157` (before camera) | `0x157FE0` camera | `0x59A96E` | First-person blend → object blend (`0x59906E`) → camera |
| `0x12E16E` (after render) | `0x128650` | `0x59A9D7` | First-person restore → object restore (`0x5990D7`) → original |
| `0x13A9C7` | `0x17EAD0` contrails | `0x59A100` | Blend both → original → restore both |
| `0x13AA28` | `0x179DF0` effects | `0x59A1DE` | Blend both → original → restore both |

The last two wrappers pass on one stack argument and return with `ret 4`. All hooks preserve flags, general registers and XMM0–7.

## 7. Game data used

**Game time** (`[0x51DF54]`): `+1` paused, `+2` tick rate, `+8` tick number, `+0xC` speed, `+0x10` fraction of a tick not yet simulated (the blend factor `t`).

**Object table** (`[0x4ECBD0]`): `+0x20` maximum count, `+0x24` entry size (12), `+0x29` valid, `+0x2C` signature `0x64407440`, `+0x44` entry array. Entry: `+0` salt (16-bit), `+8` object pointer.

**Object:** `+0x14` parent, `+0x18` parent node, `+0x64` position, forward, up (9 floats), `+0x114` node block size, `+0x116` node block offset.

**Node matrix** (52 bytes): scale, forward[3], left[3], up[3], position[3].

## 8. World-object interpolation

**Snapshot** (up to 2048 objects): store handle (`salt<<16 | index`), parent, parent node, transform and node block. A node block must be a multiple of 52 bytes and at most `0x4000`. The node pool holds `0x30000` bytes; beyond that only the transform is kept and the overflow counter rises.

**Blend** runs only if enabled, not paused, speed > 0, the current tick is snapshot tick + 1, and `0 ≤ t < 1`. Every value is `previous + (current − previous) × t`.

- Objects are matched by handle. Unchanged data is skipped.
- A squared jump over 4.0 (teleport) is not blended, checked on node 0, on each node and on the transform.
- Rotation: if the old and new forward or up vectors are more than 90° apart, the rotation is left as is. Otherwise blend both, normalise forward, make up perpendicular to it and normalise.
- For nodes, left = up × forward, flipped if it points against the current left (mirrored nodes).
- The transform is blended only while parent and parent node are unchanged.
- The current values are saved first.

**Restore** copies the saved values back if the object still has the same salt and address.

| Control address | Meaning |
|---|---|
| `0x59A000` | Magic `INT2` |
| `0x59A004` | **Master switch**, 1 = on, 0 = off (both interpolations) |
| `0x59A008` | Blend passes |
| `0x59A00C` | Objects blended last pass |
| `0x59A010` | Node pool overflows |
| `0x59A014` | Snapshots |
| `0x59A018` | Last `t` |
| `0x59AFC0` | First-person switch |
| `0x59AFC4` | First-person squared jump limit (float 0.25) |

Working memory: `0x59B000` counters, `0x59B020` saved nodes, `0x5CB020` previous nodes, `0x5FB020` restore records, `0x617020` snapshot table (56 bytes per object).

## 9. First-person interpolation

The data block is at `[0x4F6498]`: 4 players, `0x20CC` bytes each.

| Player offset | Meaning |
|---|---|
| `+0` | Flags (bit 2: animation camera matrix valid) |
| `+4` | Unit handle |
| `+0x0C`, `+0x101C` | Two weapon slots (second is for dual wielding) |
| `+0x2094` | Camera node index |
| `+0x2098` | Animation camera matrix |

| Slot offset | Meaning |
|---|---|
| `+0` | Flags (bit 0: active) |
| `+4` | Weapon handle |
| `+0xF4`, `+0xF8` | Model identifiers |
| `+0x304` | Node count (1–64) |
| `+0x308` | Node matrices, relative to the camera |

A slot is blended only if unit, player field `+8`, weapon, both models and node count all match the snapshot, so weapon swaps don’t morph. The blend uses the same maths as above, with a jump limit of 0.25. The camera matrix is blended if the unit and camera node index match. State lives at `0x634000` (`0x3440` per player) and `0x641120` (camera, `0x78` per player).

## Credits

The two 60 FPS bytes come from the existing [60 FPS Patch](https://github.com/icup321/XboxGraphicalPatches/blob/main/60%20FPS%20Patches/Halo%202%20(60%20FPS%20Patch%20for%20v1.5).ips) for v1.5. [Project Cartographer](https://www.cartographer.online/) and [Halo 2 HD Mod](https://github.com/grimdoomer/Halo-2-HD) used as references. 
