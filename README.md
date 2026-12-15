# Feature Tree — game API → payload → native

How RosInternalDP works, top to bottom. Every feature is traced from the **game's own Python API surface** (discovered by the in-process dumper), through the **live payload** that runs inside the game, to the **native Win32/D3D9 side** that draws and injects.

---

## 0. The layer model (get this right first)

There are four layers. Two of them live inside `src\features\bridge_script.h`, as raw string literals, and they are **different programs**.

```
src\features\bridge_script.h
│
├─ kScriptDump   (line 6)   ← a Python program. Runs in the game. Writes sdkdump\.
│     │
│     └──►  sdkdump\        ← 1675 stub files. The discovered API surface.
│              │              Bodies are `...`. Only signatures/names are real.
│              │
│              ▼  (developer reads these to learn class + method names)
│
└─ kScript      (line 428)  ← the LIVE payload. Runs in the game. Does the features.
      │
      │  mirrored out to scripts\rosleg_bridge.py by scripts\extract_bridge_script.py
      │  (header → file only. never the reverse.)
      │
      ▼
   src\  (native)           ← parse the payload's UDP frames, draw, inject input.
```

**The direction that is correct:**

1. `kScriptDump` (header:6) introspects the running game's `BigWorld` module tree and writes one stub file per found class into `D:\ROS\RosInternalDP\sdkdump\` (`OUTPUT_DIR` at header:21).
2. `sdkdump\*.py` are **stubs only** — `def f(self, a): ...` with no body. They exist to give exact class names, method names, argument names and defaults.
3. The developer reads those stubs and hand-writes `kScript` (header:428), the real payload.
4. `scripts\extract_bridge_script.py` pulls `kScript` back out of the header into `scripts\rosleg_bridge.py` — a readable mirror for editing and grepping. It is **read-only on the header**; it never writes back.
5. Native `src\` receives frames on UDP `127.0.0.1:27015` and draws.

**What is stale — do not use as feature source:**

`scripts\00_core.py`, `10_world.py`, `20_aim.py`, `30_trajectory.py`, `40_esp.py`, `50_movement.py`, `55_weapon.py`, `60_loot.py`, `75_diag.py`, `90_tick.py` — an **old split-module tree**. It is missing modules the live payload has (`70_graphics.py`), uses a different slot map, and `scripts\gen_bridge_script.py` says in its own docstring that regenerating from these would overwrite the live script with an older one. **Do not read these as the feature source. Do not run the generator.**

Authoritative payload = `src\features\bridge_script.h` `kScript` (header:428).
Editable mirror = `scripts\rosleg_bridge.py` (produced by `extract_bridge_script.py`, read-only on the header).

---

## 1. Feature → dump class/line → payload line → native file

Line numbers below are 1-based and verified against the current tree.

| Feature | sdkdump stub (class @ line) | Payload (`rosleg_bridge.py` @ line) | Native (`src\`) |
|---|---|---|---|
| **ESP boxes / skeleton / bones** | `player\appearance\PlayerCommonAppear.py` — `PlayerCommonAppear` @3888 | `_pb_collect` @2031, `_pb_esp_frame` @2238, `_pb_esp_loop` @2340, `_pb_bone_text` @1752 | `hooks\render.cpp` (713 L), `features\bridge.cpp` (1130 L) |
| **ESP world→screen** | `weapon\MechanicalEvaluator.py` — `Camera` @33, `WorldToScreenPoint` @52 | `_pb_w2s_get` @312, `_pb_w2s_cached` @349, `_pb_joint_screen` @594 | `hooks\render.cpp` |
| **ESP feet/head position** | `Globals.py` — `MoveUnit` @49; `helpers\move_unit.py` — `MoveUnit` @140 | `_pb_feet` @373, `_pb_head` @417, `_pb_head_pos` @428, `_pb_veh_pos` @383 | `features\bridge.cpp` |
| **ESP bones** | `player\appearance\PlayerFPAppear.py` — `MechanicalEvaluator` @520 | `_pb_model` @477, `_pb_bonemap` @490, `_pb_bw_try` @534, `_pb_boneworld` @545 | `features\bridge.cpp` |
| **ESP enemy filter / team** | `player\appearance\PlayerCommonAppear.py` @3888 | `_pb_team_id` @784, `_pb_squad_member` @803, `_pb_enemy` @842 | — |
| **Chams (outline through walls)** | `player\appearance\PlayerCommonAppear.py` — `showOutLine` @4231; `player\appearance\iDress.py` — `showOutLine` @1257; `DtsProp.py` — `showOutLine` @230 | `_pb_chams_color` @1784, `_pb_chams_mesh` @1899, `_pb_chams_set` @1908, `_pb_chams_tick` @1981 | `hooks\render.cpp` |
| **Aimbot (camera aim)** | `weapon\ShootAssist.py` — `ShootAssist` @1616, `_getEulerAngleOffset` @1644, `onRotateCameraNoFilter` @1687 | `_pb_aim` @1026, `_pb_aim_screen` @1018, `_pb_pick_px` @1383, `_pb_pick_angle` @1406 | `hooks\wndproc.cpp` (input), `features\bridge.cpp` |
| **Aimbot 360 / angle mode** | `weapon\ShootAssist.py` @1616 | `_pb_pick_angle` @1406, `_pb_state_set` @1444, `_pb_cam_look` @2947, `_pb_cam_dir` @2991 | `features\bridge.cpp` |
| **Bullet track / silent aim** | `weapon\rail.py` — `Rail` @326, `GunRail` @138; `weapon\DtsRail.py` — `GunRail` @209/@319, `Rail` @368 | `_pb_trajectory` @1470, `_pb_traj_redir` @1321, `_pb_redir` @1259, `_pb_wtraj` @1335, `_pb_silgen` @1308 | — (pure payload rewrite) |
| **Bullet target picking** | `weapon\rail.py` — `getBulletSpace` @151 | `_pb_target_pt` @1352, `_pb_origin` @1297, `_pb_state_clear` @1465 | — |
| **Recoil** | `weapon\MechanicalEvaluator.py` — `setChargeVRecoil` @158, `getMaxVRecoil` @132, `updateAim` @165 | `_pb_nrs_install` @1545, `_pb_nrs_tick` @1619 | — |
| **Spread** | `weapon\MechanicalEvaluator.py` — `getScatter` @137 | `_pb_nrs_install` @1545 (`ns` flag), `_pb_wconst` @1529, `_pb_wnoop` @1537 | — |
| **No reload / no spread constants** | `weapon\DtsWeaponFactory.py` — `GunRail` @1197, `getBulletSpace` @1210; `weapon\WeaponFactory.py` — `GunRail` @1046, `getBulletSpace` @1059 | `_pb_nrs_install` @1545, `_pb_wpn_class_list` @4135, `_pb_wpn_bind` @4163 | — |
| **Weapon rail rebind on swap** | `weapon\rail.py` — `onReloadSucceed` @173/@353; `weapon\DtsRail.py` — `onReloadSucceed` @ many; `weapon\DtsWeaponFactory.py` — `onReloadSucceed` @1232 | `_pb_setrail_wrap` @4206, `_pb_rail_live` @4185, `_pb_rail_install` @4219, `_pb_weapon_tick` @4237 | — |
| **Weapon identity / kind** | `weapon\WeaponController.py` — `Camera` @620, `WorldToScreenPoint` @639 | `_pb_weapon_objects` @877, `_pb_weapon_kind` @900, `_pb_flag` @935 | `features\bridge.cpp` |
| **FOV / scope state** | `weapon\MechanicalEvaluator.py` — `Camera` @33 | `_pb_cam_fov` @954, `_pb_scoped` @988 | — |
| **Fly / noclip** | `Globals.py` — `MoveUnit` @49 | `_pb_fly_tick` @3378, `_pb_fly_hold` @3195, `_pb_fly_force` @3257, `_pb_fly_drive` @3356, `_pb_fly_grav` @3069 | — |
| **MoveUnit wrap (position write)** | `Globals.py` — `MoveUnit` @49; `helpers\move_unit.py` @140 | `_pb_lu_own` @2462, `_pb_lu_apply` @2539, `_pb_lu_wrap` @2606, `_pb_lu_install` @2662, `_pb_moveunit` @2715 | — |
| **Speed multiplier** | `player\logic_ctrls\DTSSpeedManager.py` — `Camera` @45 | `_pb_speedmgr` @3474, `_pb_spd_install` @3753, `_pb_spd_apply_scale` @3599, `_pb_speed_tick` @3792 | — |
| **Player character scan** | `Globals.py` — `MoveUnit` @49 | `_pb_chars` @3031, `_pb_class_scan` @2621, `_pb_ctrl` @3525 | — |
| **No damage** | — (game-side hook) | `_pb_nd_own` @3869, `_pb_nd_wrap` @3895, `_pb_nd_install` @3907 | — |
| **Teleport** | `Globals.py` — `MoveUnit` @49 | `_pb_tp_apply` @3959, `_pb_tp_move` @4013, `_pb_tp_save` @3951, `_pb_tp_air_pos` @4048 | — |
| **Aim crosshair overlay** | `ui\ingame\aim\AimCross.py` — `AimCross` @4 | `_pb_aim_screen` @1018 | `hooks\render.cpp`, `menu\ui.cpp` |
| **Gyro sight** | `player\logic_ctrls\GyroscopeSight.py` — `GyroscopeSight` @104 | `_pb_cam_objs` @2778, `_pb_cam_look` @2947 | — |
| **Loot ESP** | `weapon\DtsWeaponFactory.py` `GunRail` @1197 (item metadata probe) | `_pb_loot_srcs` @4300, `_pb_loot_lines` @4682, `_pb_item_name` @4511, `_pb_loot_amount` @4658 | `hooks\render.cpp` |
| **Loot item naming** | — (runtime table) | `_pb_loot_data_name` @4439, `_pb_diag_name_lookup` @5341 | — |
| **Hide bots** | — | `_pb_collect` @2031 (filter) | — |
| **Hitbox scale** | `weapon\MechanicalEvaluator.py` @91 | `_pb_collect` @2031 (size), `_pb_head` @417 | — |
| **Potato graphics (FPS)** | — (Unity module tree) | `_pb_gfx_mod` @4785, `_pb_gfx_do_apply` @4861, `_pb_gfx_knobs` @5057, `_pb_gfx_tick` @5095 | — |
| **Auto-match** | — | `_pb_cfg_apply` @156 | — |
| **Skin override** | — | `_pb_cfg_apply` @156 | — |
| **TeleKill** | `weapon\rail.py` @326 | `_pb_tk_tick` @6578 | — |
| **Config wire (menu → payload)** | — | `_pb_cfg_apply` @156, `_pb_cfg_poll` @196, `_pb_cfg` @219, `_pb_aimcfg` @223, `_pb_cfg_flag` @228 | `features\bridge.cpp`, `menu\menu.cpp` |
| **Frame sender** | — | `_pb_send` @34, `_pb_esp_frame` @2238, `_pb_esp_loop` @2340 | `features\bridge.cpp` |
| **Health read** | `player\appearance\PlayerCommonAppear.py` @3888 | `_pb_health_value` @232, `_pb_health` @251 | — |
| **Diagnostics / runtime dump** | the whole `sdkdump\` concept, inverted | `_pb_diag_text` @5450, `_pb_diag_dump` @5851, `_pb_diag_paths` @5833, `_pb_diag_props` @5398 | `features\python_console.cpp` (439 L) |
| **Tick / bootstrap** | — | `_pb_start` @6621, `_pb_tick` @6630, `_pb_move_tick` @3828, `_pb_diag_tick` @5887 | `dllmain.cpp`, `features\bridge.cpp` |

---

## 2. The payload tree — `kScript` (header:428) = `scripts\rosleg_bridge.py` (6,630+ lines, 181 `_pb_*`)

Module banners are the `# -*- coding: utf-8 -*-` blocks. Verified banner line numbers:

```
scripts\rosleg_bridge.py
│
├── @1     CORE          wire, settings contract, health
│           _pb_send @34              UDP frame sender → 127.0.0.1:27015
│           _pb_cfg_apply @156        menu settings, one line per change
│           _pb_act_pop @190          activity popup
│           _pb_cfg_poll @196         socket 27016 poll
│           _pb_cfg @219 / _pb_aimcfg @223 / _pb_cfg_flag @228
│           _pb_health_value @232 / _pb_health @251
│
├── @278    WORLD         space, cameras, math, world→screen
│           _pb_wrap @283             generic method wrap
│           _pb_space @298            BigWorld space resolve
│           _pb_w2s_get @312 / _pb_w2s_cached @349
│           _pb_feet @373 / _pb_head @417 / _pb_head_pos @428
│           _pb_norm @473 / _pb_model @477 / _pb_bonemap @490
│           _pb_bw_try @534 / _pb_boneworld @545 / _pb_joint_screen @594
│           _pb_cam_pos @643 / _pb_vis @666
│           _pb_team_id @784 / _pb_squad_member @803 / _pb_enemy @842
│           _pb_weapon_objects @877 / _pb_weapon_kind @900 / _pb_flag @935
│           _pb_cam_fov @954 / _pb_scoped @988
│
├── @927    CAMERA AIM    (banner sits at 927; aim block runs to ~1203)
│           _pb_aim_screen @1018
│           _pb_aim @1026             ← camera-only aimbot
│
├── @1203   TRAJECTORY    silent aim, 360, bullet track
│           _pb_idq @1219 / _pb_wq @1235 / _pb_isvec @1249 / _pb_in_range @1253
│           _pb_redir @1259 / _pb_origin @1297 / _pb_silgen @1308
│           _pb_traj_redir @1321 / _pb_wtraj @1335
│           _pb_target_pt @1352 / _pb_pick_px @1383 / _pb_pick_angle @1406
│           _pb_state_set @1444 / _pb_state_clear @1465
│           _pb_trajectory @1470     ← entry point
│           _pb_find_class @1500 / _pb_wrap_once @1514
│           _pb_wconst @1529 / _pb_wnoop @1537
│           _pb_nrs_install @1545     ← recoil + spread cancellation
│           _pb_nrs_tick @1619
│
├── @1643   ENTITY WALK / ESP
│           _pb_ent_meta @1691 / _pb_ent_stat @1719
│           _pb_headw @1736 / _pb_bone_text @1752
│           _pb_chams_color @1784 / _pb_chams_mr_class @1813
│           _pb_chams_candidates @1826 / _pb_chams_mesh @1899
│           _pb_chams_set @1908 / _pb_chams_unset @1947 / _pb_chams_restore @1965
│           _pb_chams_tick @1981
│           _pb_collect @2031         ← entity walk, caches stat+bone
│           _pb_esp_frame @2238       ← box projected on render frame
│           _pb_esp_loop @2340 / _pb_esp_loop_kick @2360
│
├── @2330   FRAME SENDER
│           _pb_send @34 (core) + _pb_esp_frame @2238 (loop body)
│
├── @2373   MOVEMENT      MoveUnit wrap, fly, speed, no-damage, teleport
│           _pb_mu_ok @2389 / _pb_neox @2394 / _pb_mu_mine @2411
│           _pb_lu_pos @2435 / _pb_lu_d2 @2452 / _pb_lu_own @2462
│           _pb_fly_write @2518 / _pb_lu_apply @2539 / _pb_lu_wrap @2606
│           _pb_class_scan @2621 / _pb_lu_install @2662 / _pb_moveunit @2715
│           _pb_move_vec @2767 / _pb_cam_objs @2778 / _pb_dir_of @2847
│           _pb_scene_cam @2861 / _pb_n3 @2875 / _pb_mat_vals @2882
│           _pb_mat_dir @2913 / _pb_cam_look @2947 / _pb_cam_dir @2991
│           _pb_chars @3031
│           _pb_fly_grav @3069 / _pb_fly_off @3111 / _pb_fly_recover @3165
│           _pb_fly_hold @3195 / _pb_fly_stopvel @3228 / _pb_fly_setpos @3250
│           _pb_fly_force @3257 / _pb_fly_progress @3284 / _pb_key_held @3316
│           _pb_vec_mag @3343 / _pb_fly_drive @3356 / _pb_fly_tick @3378
│
├── @2425   NOCLIP       (same MoveUnit machinery, flag-driven)
│
├── @3551   SPEED         SpeedManager wrap
│           _pb_sm_ok @3468 / _pb_speedmgr @3474 / _pb_ctrl @3525
│           _pb_spd_mult @3572 / _pb_spd_count @3588 / _pb_spd_apply_scale @3599
│           _pb_spd_calc_probe @3668 / _pb_spd_classes @3694
│           _pb_spd_install @3753 / _pb_speed_tick @3792 / _pb_move_tick @3828
│
├── @3860   NO DAMAGE
│           _pb_nd_own @3869 / _pb_nd_on @3888 / _pb_nd_wrap @3895 / _pb_nd_install @3907
│
├── @3934   TELEPORT
│           _pb_tp_tuple @3944 / _pb_tp_save @3951 / _pb_tp_apply @3959
│           _pb_tp_move @4013 / _pb_tp_grace @4023 / _pb_tp_grace_on @4035
│           _pb_tp_air_pos @4048 / _pb_tp_drain @4089
│
├── @4122   WEAPON RAIL
│           _pb_wpn_class_list @4135 / _pb_wpn_bind @4163
│           _pb_rail_ok @4172 / _pb_rail_live @4185
│           _pb_setrail_wrap @4206     ← game swaps rail instance on weapon change
│           _pb_rail_install @4219 / _pb_weapon_tick @4237
│
├── @4247   LOOT
│           _pb_loot_bind @4278 / _pb_loot_srcs @4300 / _pb_loot_prop_srcs @4366
│           _pb_loot_clean @4401 / _pb_loot_field @4423 / _pb_loot_data_name @4439
│           _pb_loot_probe @4474 / _pb_item_name @4511
│           _pb_loot_int @4603 / _pb_loot_pid @4621 / _pb_loot_iid @4629
│           _pb_loot_amount @4658 / _pb_loot_lines @4682
│
├── @4738   GFX           "potato" mode — Unity quality knobs
│           _pb_gfx_mod @4785 / _pb_gfx_set @4792 / _pb_gfx_get @4807
│           _pb_gfx_num @4819 / _pb_gfx_pct @4828 / _pb_gfx_scaled @4839
│           _pb_gfx_log @4846 / _pb_gfx_do_apply @4861 / _pb_gfx_do_restore @4954
│           _pb_gfx_begin @5006 / _pb_gfx_finish @5013 / _pb_gfx_step @5035
│           _pb_gfx_knobs @5057 / _pb_gfx_sig @5088 / _pb_gfx_tick @5095
│
├── @5146   DIAG          runtime introspection (the dumper, inverted)
│           _pb_diag_repr @5162 / _pb_diag_attrs @5176 / _pb_diag_code @5214
│           _pb_diag_callables @5269 / _pb_diag_fields @5288
│           _pb_diag_section @5308 / _pb_diag_named @5326
│           _pb_diag_name_lookup @5341 / _pb_diag_props @5398
│           _pb_diag_text @5450 / _pb_diag_paths @5833
│           _pb_diag_dump @5851      ← prints rail magazine + DtsProp identity pairs
│           _pb_diag_tick @5887
│
└── @6614   TELEKILL
            _pb_tk_tick @6578
            _pb_start @6621 / _pb_tick @6630
```

---

## 3. Live config slots — `_C_*` (mirrored by `PushAimConfig` in `esp.cpp`)

0–70, 71 total. **The 0–29 map in `scripts\00_core.py` is dead** — it predates the rail/flight/loot/gfx blocks.

```
 0 _C_AIM_ON          11 _C_NORECOIL        22 (unused)          33 _C_FLY_SPEED
 1 _C_AIM_MODE        12 _C_NOSPREAD        23 (unused)          34 _C_SPEED_ON
 2 _C_AIM_FOV         13 _C_TRJ_ON          24 (unused)          35 _C_SPEED_FACTOR
 3 _C_AIM_SMOOTH      14 _C_TRJ_FOV         25 (unused)          36 _C_LOOT_ON
 4 _C_AIM_POWER       15 _C_TRJ_BONE        26 (unused)          37 _C_LOOT_RANGE
 5 _C_AIM_VIS         16 _C_TRJ_RANGE       27 (unused)          38 _C_LOOT_FLAGS
 6 _C_AIM_IGNKN       17 _C_TRJ_VIS         28 _C_HIDE_BOTS      39 _C_NORELOAD  ✝ removed
 7 _C_AIM_BONE        18 _C_TRJ_MODE        29 _C_ESP_ON         40 _C_INFAMMO   ✝ removed
 8 _C_W               19 (unused)           30 _C_SKEL           41 _C_HITBOX_ON
 9 _C_H               20 (unused)           31 _C_ESP_VIS ✝      42 _C_HITBOX_SIZE
10 _C_AIM_RANGE       21 (unused)           32 _C_FLY_ON         43 _C_POTATO_ON
                                                                  44..60 potato knobs
61 _C_AUTOMATCH  62 _C_SKIN_ON  63 _C_SKIN_ID  64 _C_CHAMS
65 _C_RESERVED65  66 _C_TELEKILL  67 _C_NODMG  68 _C_RESERVED68
69 _C_AIM_STRONG  70 _C_AIM_360   (_C_COUNT = 71)
```

✝ = retired. Payload ignores it, menu should not offer it. `39`/`40` were client-side lies (never reload / infinite ammo) and are always 0.

Index order is a **wire contract**: `_pb_cfg` @219 and `PushAimConfig` in `esp.cpp` are two ends of the same format. Never reorder one side alone.

---

## 4. Native side — `src\`

Reads the payload's frames, draws them, feeds input back.

| File | Lines | Bytes | Role |
|---|---:|---:|---|
| `features\bridge_script.h` | 6626 | 240,788 | `kScriptDump` @6 · `kScript` @428. Both programs, one header. |
| `features\bridge.cpp` | 1130 | 47,600 | Frame parse, entity table, config push, UDP sockets 27015/27016 |
| `features\bridge.h` | 32 | 739 | Frame struct + entry declarations |
| `features\host_symbols.cpp` | 375 | 14,463 | Resolve game-internal symbols for the host side |
| `features\host_symbols.h` | 47 | 1,998 | — |
| `features\python_console.cpp` | 439 | 18,868 | In-game Python REPL — where the dumper gets run by hand |
| `features\python_console.h` | 13 | 429 | — |
| `hooks\render.cpp` | 713 | 27,511 | ESP boxes, skeleton, bones, loot labels, crosshair |
| `hooks\render.h` | 23 | 765 | — |
| `hooks\d3d9.cpp` | 461 | 22,900 | Device init, resolve D3D9 vtable |
| `hooks\present.cpp` | 262 | 11,601 | `IDirect3DDevice9::Present` hook |
| `hooks\swapbuffers.cpp` | 71 | 2,377 | Fallback present path |
| `hooks\wndproc.cpp` | 677 | 25,972 | Input — menu keys, aim hotkeys, config writes |
| `hooks\hooks.h` | 27 | 1,032 | — |
| `menu\menu.cpp` | 1205 | 63,818 | Menu logic, `PushAimConfig` |
| `menu\menu.h` | 7 | 136 | — |
| `menu\ui.cpp` | 1167 | 63,345 | Immediate-mode draw |
| `config\config.cpp` | 281 | 12,006 | Settings persist |
| `config\config.h` | 85 | 3,815 | — |
| `log.cpp` | 446 | 20,119 | — |
| `log.h` | 14 | 356 | — |
| `common.h` | 14 | 245 | — |
| `dllmain.cpp` | 26 | 922 | Attach/detach, thread spawn |

---

## 5. What routes where — the short version

- **Camera aim** = `_pb_aim` @1026. Writes camera rotation via `ShootAssist.onRotateCameraNoFilter` (@1687). Smoothing/power/FOV are pure payload math.
- **Silent aim / 360 / bullet track** = `_pb_trajectory` @1470. Rewrites the *trajectory*, never the camera. `_pb_wtraj` @1335 hooks the game's trajectory generator; `_pb_redir` @1259 retargets.
- **Recoil** = cancelled at the **write**, not the getter. `setChargeVRecoil` @158 → `CameraAffector.set_recoil`. Zeroing `getMaxVRecoil` @132 feeds `updateAim(maxVRecoil)` @165 and **freezes the gun** — this has bitten before.
- **Spread** = `_pb_nrs_install` @1545 forces the `ns` flag. Trajectory mode implies zero scatter automatically.
- **ESP** = built in `_pb_collect` @2031 (50 Hz), projected in `_pb_esp_frame` @2238 **inside the `MoveUnit.LateUpdate` wrap** — not on the script tick. That's why boxes track motion and don't lag.
- **Frame sender** = `_pb_send` @34, 100 Hz pump with a 6 ms gate, chunked so no single datagram exceeds 65507 bytes.
- **ESP wire format** = per enemy `fsx fsy hsx hsy` then 23 numerics then `name|bones|weaponKind`. Loot lines prefixed `L`. UDP to `127.0.0.1:27015`; config socket `27016`.
- **Rail rebind** = `_pb_setrail_wrap` @4206 exists because the game **swaps the rail instance on weapon change**. Without it, recoil/spread suppression targets a dead object after every swap.
- **`sdkdump` is stubs only.** Field names that the stubs don't carry — rail magazine container, `DtsProp` identity pair — come from `_pb_diag_dump` @5851 **at runtime**, not from disk.
