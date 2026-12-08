# Test index

One row per test. Binary = first 8 hex of the SHA-256 of `NMXGPU` (or `NMIntelFB` for RTX tests). Details live in the
phase file; open only the row you need.

| Test | Date | Binary | Change under test | Result | Phase file |
| --- | --- | --- | --- | --- | --- |
| 0 | 10-15 | `33aa04a8` | stock 2.0.2 | i915 never probes (xe wins the ID match) | [00-05](00-05-binary-patches.md) |
| 1 | 10-15 | `10538014` | patch 1 | boot freeze, `PPS state mismatch` loop (no PCH) | [00-05](00-05-binary-patches.md) |
| 2 | 10-15 | `11c2f5bb` | patches 1–2 | boots; `Device initialization failed (-102)` | [00-05](00-05-binary-patches.md) |
| 3 | 10-15 | `8fda0afb` | + patch 3 (debug) | -102 = `intel_dp_tunnel_mgr_init` stub | [00-05](00-05-binary-patches.md) |
| 4 | 10-15 | `1378bc32` | + patch 4 | `Initial modeset failed, -102` (tunnel check stub) | [00-05](00-05-binary-patches.md) |
| 5 | 10-15 | `c55a4432` | patches 1–5 | **i915 drives the GPU**; bridge `vmap` -102 → DC6 black | [00-05](00-05-binary-patches.md) |
| 6 | 10-15 | `df90b1b5` | own build, 0001–0005 | shifted console image, freeze | [06-14](06-14-display-bridge.md) |
| 7 | 10-15 | `da43cdbb` | 0006 GOP takeover | black, freeze; GGTT 0 owned by error capture | [06-14](06-14-display-bridge.md) |
| 8 | 10-16 | `8e8a8f8e` | 0007–0008 hold GGTT | flag bit 0 in boot fb address; freeze after WS | [06-14](06-14-display-bridge.md) |
| 9 | 10-16 | `775e893a` | 0009 wakeref | attach returned, freeze later, no log | [06-14](06-14-display-bridge.md) |
| 10 | 10-16 | `06f83e7a` | 0010 NVRAM trail | freeze between `lit` and `published` | [06-14](06-14-display-bridge.md) |
| 11 | 10-16 | `157d5e78` | 0011 finer trail | attach completes; `tk-obj` | [06-14](06-14-display-bridge.md) |
| 12 | 10-16 | `821d791c` | 0012 beat | freeze < 2 s after IOFramebuffer registers | [06-14](06-14-display-bridge.md) |
| 13 | 10-16 | `6ebb4854` | 0013 per-call trail | stops inside `NMXGPUFB::start`; stolen `-ENOSPC` | [06-14](06-14-display-bridge.md) |
| 14 | 10-16 | `95984416` | 0014 hold stolen pages | **takeover works** (`took`); still freezes | [06-14](06-14-display-bridge.md) |
| 15 | 10-16 | `ff044b86` | 0015, `fb=2` | **no freeze**; panel image frozen (FBC/PSR) | [15-24](15-24-drm-userspace.md) |
| 16 | 10-16 | `8ce69ba8` | 0016 no FBC/PSR | panel live; ANV 0 devices | [15-24](15-24-drm-userspace.md) |
| 17 | 10-16 | `8ce69ba8` | `tools/probe` | every DRM open fails (no vnode) | [15-24](15-24-drm-userspace.md) |
| 18 | 10-16 | `47133df7` | 0017 vnode | **desktop via i915** (IONDRV); open → ENXIO | [15-24](15-24-drm-userspace.md) |
| 19 | 10-16 | `7a16c6ad` | 0018 ENXIO=ok | `driver i915 1.6.0`; libdrm/`GET_PCIINFO` fail | [15-24](15-24-drm-userspace.md) |
| 20 | 10-16 | `8f2b4b6f` | 0019 + libdrm-0001 | ANV reaches GPU; freeze (RCU) | [15-24](15-24-drm-userspace.md) |
| 21 | 10-16 | `5b738a60` | 0020 io log | RCU `synchronize_rcu` spin (panic TLB timeout) | [15-24](15-24-drm-userspace.md) |
| 22 | 10-16 | `9a361f0e` | 0021 RCU | freeze ~4 min, WS loops `RM refused` | [15-24](15-24-drm-userspace.md) |
| 23 | 10-16 | `2f1e7630` | 0022–0023 | macOS watchdog kills stuck WindowServer | [15-24](15-24-drm-userspace.md) |
| 24 | 10-16 | `7fd87526` | 0024 no NMXAccel w/o our fb | **desktop stable; ANV sees RPL-P** | [15-24](15-24-drm-userspace.md) |
| RTX-1 | 10-16 | `3b86a1e1` | NMIntelFB | boot freeze, no log | [rtx](rtx-1-7-nmintelfb.md) |
| RTX-2 | 10-16 | `9dbd6128` | intelfb-0002 | hang in `registerPowerDriver` | [rtx](rtx-1-7-nmintelfb.md) |
| RTX-3 | 10-16 | `261eca1c` | intelfb-0003 dep ID first | `start` ok; black + freeze later | [rtx](rtx-1-7-nmintelfb.md) |
| RTX-4 | 10-16 | `65901097` | intelfb-0004/5 | full `open`; freeze after `setInterruptState` | [rtx](rtx-1-7-nmintelfb.md) |
| RTX-5 | 10-16 | `bf5091eb` | intelfb-0006 beat | VBL blocks HIGH thread_call group | [rtx](rtx-1-7-nmintelfb.md) |
| RTX-6 | 10-16 | `2119d10f` | intelfb-0007 own threads | black; NVRAM stops recording ~20 s | [rtx](rtx-1-7-nmintelfb.md) |
| RTX-6b | 10-16 | `2119d10f` | `dep=0` | hang in `registerPowerDriver` | [rtx](rtx-1-7-nmintelfb.md) |
| RTX-7 | 10-16 | `e2c417e7` | intelfb-0008 delay 45 s | same freeze → path parked | [rtx](rtx-1-7-nmintelfb.md) |
| 25 | 10-16 | `483a5ae5` | 0025 VBL thread, `fb=1` | stops after `fb-started`: NULL `IOFBController` | [25-32](25-32-framebuffer.md) |
| 26 | 10-16 | `838aa8d3` | 0026 own dependent ID | **desktop on `NMXGPUFB` 144 Hz**; glitches | [25-32](25-32-framebuffer.md) |
| 27 | 10-16 | `3fc8feaf` | 0027 VBL on, drop IONDRV | VBL ok; `ndrv-none` | [25-32](25-32-framebuffer.md) |
| 28 | 10-16 | `d002eae8` | 0028 find via GFX0 children | freeze: terminate of unopened IONDRV | [25-32](25-32-framebuffer.md) |
| 29 | 10-16 | `a954ffc0` | 0029 terminate after open | panic in `AppleUpstreamUserClientDriver` | [25-32](25-32-framebuffer.md) |
| 30 | 10-16 | `52305765` | 0030 `IOService::terminate` | one IOKit fb, no freeze, same glitches | [25-32](25-32-framebuffer.md) |
| 31 | 10-16 | `c1445517` | 0031 no VBL | same glitches; aperture reads 2.6 MB/s | [25-32](25-32-framebuffer.md) |
| 32 | 10-16 | `9823079e` | 0032 shadow fb | stale 2nd WS display; **mirror → no glitches** | [25-32](25-32-framebuffer.md) |
| RTX-8 | 10-16 | `ca82df9d` | intelfb-0009 own controller | **no freeze**, full `open`, `alive`; NVAccel never registers head 4 | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-9 | 10-16 | `0d6239e0` | intelfb-0010 publish as head 0; `enable.sh` +iop | pipe registered; new WS hangs: no RM handles/VRAM | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-10 | 10-16 | `29893f31` | intelfb-0011 own NVKMS device answers NVAccel | **WS runs on RTX Metal**, VRAM ok; no frame reaches the panel (no VBL) | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-11 | 10-16 | `c07eb921` | intelfb-0012 VBL always + BAR1 size | VBL fires; CoreDisplay: "no display pipes" (fb on the Intel GPU) | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-12 | 10-16 | `b230f46f` | intelfb-0013 panel under NVRM (claim + nub) | fb now on the NVIDIA GPU; still "no display pipes": no AGDC | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-13 | 10-16 | `937ae0fa` | intelfb-0014 own AGDC lists the panel (0x980) | **"no display pipes" gone**, display online; "No plane indices" (0x921/0x711 unanswered) | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-14 | 10-16 | `a96fc475` | intelfb-0015 AGDC answers link config + plane scaler (K5) | **WS composites the desktop on the RTX**; plane 0 exists; every transaction submission fails | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-15 | 10-16 | `1d3ea017` | intelfb-0016 VRAM block as the pipe's scanout resource | **accelerated desktop on the panel** (frames copied, 0 failures; WS ~67 % CPU) | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-16 | 10-16 | `1d3ea017` | `tools/intelfb/auto.sh` enables at boot (LaunchDaemon) | **accelerated from the login window**, no restart needed | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-17 | 10-16 | NVAccel `29a7f015` | our build of nullmoth v2.1.0 NVAccel, unchanged (bridge stage 0) | **same as RTX-16** (0 failures, accelerated at login) |
| RTX-18 | 10-16 | NVAccel `41260d45` | accel-0001: `iop_memcpy` / `iop_direct` knobs, A/B at run time | **direct: −31 % per frame**, memcpy alone ±0; 0 failures | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-19 | 10-17 | NVAccel `41260d45` | `auto.sh` turns memcpy + direct on at boot | **works**: every frame direct, ~2.8 ms per frame, 0 failures | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-20 | 10-17 | NMIntelFB `6145a549`, NVAccel `a4d13738` | stage 4a: panel scans out of RAM, copy engine writes it (`ab.sh ram`) | **works**: 2.78 → 1.44 ms per frame, kernel_task per frame −46 %, no artefacts | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-21 | 10-17 | same + `auto.sh` | `auto.sh` turns the RAM scanout on at boot (direct=2) | **works**: every frame through RAM, 0 failures; but real sleep → black panel after wake (hard reboot) | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-22 | 10-17 | NMIntelFB `eaf67fa1` | display registers at sleep/wake (intelfb-0018), RAM scanout off | **black again**: every display register 0 after wake (S3 resets the display engine); not the RAM scanout | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-23 | 10-17 | NMIntelFB `59c98103`, NVAccel `659dfa20` | stage 4b: two RAM buffers flipped at vblank (`ab.sh flip`) | **works**: 3409 flips, 0 late, same CPU per frame, no artefacts | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-24 | 10-17 | same + `auto.sh` | `auto.sh` turns the flip (ram=2) on at boot | **works**: mode 2 at boot, 7840 flips, 0 late, 0 failures | [rtx-8](rtx-8-accelerated-desktop.md) |
| RTX-25 | 10-17 | NVRM `f5171d7b` (binary patch) | stage 4c: copy-engine wait sleeps instead of spinning | **works**: kernel_task 12 % → 4 %, per frame −57 %, 0 failures | [rtx-8](rtx-8-accelerated-desktop.md) |
| BL-2 | 10-17 | NMIntelFB `36afddf1` | panel brightness: backlight handler + PWM duty (intelfb-0020) | **works**: keys + slider, duty follows (49 % at half) | [rtx-8](rtx-8-accelerated-desktop.md) |
| WIFI-1 | 10-17 | SimpleMtkWlan (OverlordDev `5b791c9` + wifi-0001) | MT7921 Wi-Fi, Ethernet-type driver from source | **fails**: loads, firmware patch times out (`command 7`), no interface | [wifi-1](wifi-1-mt7921.md) |
| WIFI-2 | 10-17 | SimpleMtkWlan + wifi-0003 | dump MCU/DMA state when the patch download times out | **firmware up**: en2, scans ~22 BSSs; first MCU reply lost behind the workloop gate | [wifi-1](wifi-1-mt7921.md) |
| WIFI-3 | 10-17 | SimpleMtkWlan + wifi-0004 | MCU waits poll the interrupt; join the home network | **connects** (WPA2, DHCP); dies under load (`networkQuality`) | [wifi-1](wifi-1-mt7921.md) |
| WIFI-4 | 10-17 | SimpleMtkWlan + wifi-0005 | lost-interrupt rescue in the watchdog, silent-RX dump | **boot hang**: configd watchdog panic after link up; recovered with `-nvoff`; driver removed | [wifi-1](wifi-1-mt7921.md) |
| UPG-1 | 10-18 | nullmoth 2.3.6 + NVRM `8c8873d5`, NVAccel `8166045f` | upgrade the NVIDIA driver 2.1.0 → 2.3.6, our patches ported | **works**: guard cleared, bridge 0 failures, same boot timeline; shader cache restarted empty | [rtx-8](rtx-8-accelerated-desktop.md) |
| WIFI-5 | 10-18 | AirportMtkWlan (flxxxxddd v1.5.0 `9a9c2ea` + wifi5-0001/0002) | native Wi-Fi menu driver, Sequoia IO80211 build | **native Wi-Fi works** (menu, Keychain join, clean reboot); download 0.24 Mbit/s vs upload 18.6 (BA holes, TX ring full) | [wifi-1](wifi-1-mt7921.md) |
| WIFI-6 | 10-18 | AirportMtkWlan + wifi5-0003, NVRAM `nullmoth-wifi-band=5` | 5 GHz only (2.4 GHz at MCS 1: 4.9 down / 0.9 up) | **38 down / 5.1 up** (VHT80 ch 108); 2.4-only networks hidden; upload limited by TX queue | [wifi-1](wifi-1-mt7921.md) |
| WIFI-7 | 10-18 | AirportMtkWlan `6bb3765a` (+wifi5-0004), knob unset | prefer 5 GHz: 5 GHz scanned first, 2.4 GHz twins hidden, 2.4-only kept | **works**: all networks listed, Nardino on 5 GHz, 36.8 / 5.09 | [wifi-1](wifi-1-mt7921.md) |
| WIFI-8 | 10-18 | AirportMtkWlan `a7bfaa40` (+wifi5-0005) | data frames through firmware rate adaptation (was fixed 1/6 Mbit/s, BA off) | **works**: 37.1 down / 36.9 up (phone's ceiling); curl 38 up / 45 down | [wifi-1](wifi-1-mt7921.md) |
| WIFI-9 | 10-30 | AirportMtkWlan `dd967442` (+wifi5-0006) | lock around TX ring cleanup (boot panic: interrupt and firmware download freed the same mbuf) | pending: no recurrence over the next boots | [wifi-1](wifi-1-mt7921.md) |
| WIFI-10 | 11-13 | AirportMtkWlan `274f4c6a` (+wifi5-0007) | clear F_BGSCAN when a background scan ends outside RUN (Disconnect mid-scan left every scan/join busy) | pending: Disconnect + reconnect test | [wifi-1](wifi-1-mt7921.md) |
| WIFI-11 | 11-27 | knob `nullmoth-wifi-band=5` on `274f4c6a` | Mac on 2.4 GHz ch 7 legacy OFDM (~4 Mbit/s), no 5 GHz heard | **works**: ch 100 VHT80 2x2 (MCS 4 only) | [wifi-1](wifi-1-mt7921.md) |
| WIFI-12 | 11-27 | AirportMtkWlan `69536f72` (+wifi5-0008) | cached DMA bounce buffers (upstream `dc88cdf`; was uncached) | **works**: 81.0 down / 40.0 up with WIFI-11 (was ~4 / 24) | [wifi-1](wifi-1-mt7921.md) |
| SLEEP-1 | 10-19 | OpenCore HibernateMode=Auto, `hibernatemode 25` | hibernate instead of S3, so the GOP relights the panel | **fails**: sleep policy chose deep idle (S3), never hibernated | [sleep-1](sleep-1-hibernate.md) |
| SLEEP-2 | 10-19 | + HibernationFixup 1.5.4, `hbfx-ahbm=1` | force hibernation over the platform sleep policy | **fails**: still type 7 (S3), panel off at wake; sleep parked | [sleep-1](sleep-1-hibernate.md) |
| GUARD-1 | 10-19 | NMIntelFB `241aff3d` (intelfb-0021) | stand down when nullmoth's boot guard has NVRM off | pending | [sleep-1](sleep-1-hibernate.md) |
| HYB-1 | 10-21 | NootedGreen `356c818`+hybrid-0001, libxedrv `c37b5a4f` | hybrid H1: Iris Xe alone on Apple's TGL driver (`config-hybrid.plist`, `-nvoff`) | fail: panic, `IntelAccelerator+0x150` NULL when WindowServer opens it | [hybrid-1](hybrid-1.md) |
| HYB-2 | 10-21 | NootedGreen `9cf68511` (+hybrid-0002) | refuse the device open without the kernel task; `efi.sh hybrid` boots hybrid once | fail: same panic, guard silent; TGL accelerator probed the RTX; auto fallback worked | [hybrid-1](hybrid-1.md) |
| HYB-3 | 10-21 | NootedGreen `3f20738f` (+hybrid-0003) | injected IntelAccelerator personality limited to the iGPU (`IOPCIPrimaryMatch`); guard via `IGAccelDevice+0x108` | pass (match): desktop on the Iris Xe, heavy artifacts, BCS hang at ~30 s, no Wi-Fi (`-nvoff`) | [hybrid-1](hybrid-1.md) |
| HYB-4 | 10-21 | NootedGreen `3f20738f`, hybrid config without `-v` | drop the verbose console (it overwrites GGTT contexts, Julio 9.3) | fail: boots, same artifacts; WindowServer composited on the RTX (NVMTLDriver; NVRM/NVAccel ignore `-nvoff`) | [hybrid-1](hybrid-1.md) |
| HYB-5 | 10-21 | hybrid config without `nvaccel=1` | keep nullmoth's Metal device away from WindowServer | fail: no NVIDIA Metal device, same artifacts; NootedGreen's log is lost as "compose failure" | [hybrid-1](hybrid-1.md) |
| HYB-6 | 10-21 | HYB-5 config; one-boot daemon saves `dmesg` at 0/60/180 s | read NootedGreen's IOLog to see which fixes run on Sequoia | partial: init readable (all fixes hooked, V140 1/4); session <1 min, no runtime lines | [hybrid-1](hybrid-1.md) |
| HYB-7 | 10-21 | HYB-6; `dmesg-last` refreshed every 20 s for 10 min | runtime XeNG lines during the artifacts | BLITSCRATCH2 as on Tahoe, no hang/restart: kernel healthy, artifacts are rendering correctness | [hybrid-1](hybrid-1.md) |
| HYB-8 | 10-21 | HYB-7; boot-once runs Julio's headless Metal tests on the Iris Xe | which Metal operation renders wrong | all pass (RGBA16F atlas 1/8); glyph atlases not covered | [hybrid-1](hybrid-1.md) |
| HYB-9 | 10-21 | HYB-8 + `xe-a8test` (A8/R8 glyph-atlas replaceRegion) | are text glyphs lost in small-format atlas uploads | 0/12 wrong in all 32 cases: atlas theory disproved | [hybrid-1](hybrid-1.md) |
| HYB-10 | 10-21 | HYB-9 + NootedGreen topology from the fuses (hybrid-0004) | does the hard-coded 96-EU topology break rendering on our GT1 | no-op (hook not routed); fuses measured: 3 DSS, 48 EU | [hybrid-1](hybrid-1.md) |
| HYB-11 | 10-21 | HYB-9 + no NumSubSlices=12 patch (hybrid-0004 v2): driver uses 6 SS / 48 EU | does the real topology fix the artifacts | 6 SS / 48 EU reported; artifacts unchanged | [hybrid-1](hybrid-1.md) |
| HYB-12 | 10-21 | HYB-11 + `xe-catest` (16 CoreAnimation primitives via CARenderer, PNG) | which CoreAnimation path breaks on the Xe | bug reproduced offscreen: rotated quad loses a triangle, path stripes, text/icon/opacity missing; textures and axis-aligned quads fine | [hybrid-1](hybrid-1.md) |
| HYB-13 | 10-21 | HYB-12 + `xe-geomtest` (rotated square drawn 9 ways in plain Metal) | which geometry path breaks | inconclusive: all tiles dark (MSAA resolve was the only clear, test flaw); catest losses changed between boots (rotated now OK, corner radius now cut) | [hybrid-1](hybrid-1.md) |
| HYB-14 | 10-21 | HYB-13, geomtest with separate passes + catest ×3 | geometry path; in-boot variation | plain geometry = RTX; MSAA black and GPU restart; catest after the restart almost perfect (blur missing) | [hybrid-1](hybrid-1.md) |
| HYB-15 | 10-21 | HYB-14 + full GT reset before Apple's start (`-ngreenbootgdrst`) | firmware engine state | panic 25 s: divide error in fbTimingsWorker (link N = 0) | [hybrid-1](hybrid-1.md) |
| HYB-15b | 10-21 | HYB-15 + timings worker checks TRANS_LINK_N1 (hybrid-0006) | firmware engine state | pending | [hybrid-1](hybrid-1.md) |
| UPG-2 | 10-21 | nullmoth 2.5.0 + NVRM `7da4dc21`, NVAccel `410790ed` | upgrade the NVIDIA driver 2.3.6 → 2.5.0 (NVIDIA 615), our patches ported | **fails**: black blinks; iop_blank 141, copy 2.93 ms/frame (was 1.44), GPU-wait timeouts; rolled back | [rtx-8](rtx-8-accelerated-desktop.md) |
| UPG-3 | 10-24 | nullmoth 2.5.4 + NVRM `cb2748c5`, NVAccel `8a251750` | upgrade 2.3.6 → 2.5.4: did 2.5.1–2.5.4 fix UPG-2's black blinks? | partial: blinks for ~5 min after the first boot (both copy modes, iop_blank 291), then 0; copy ~2.4 ms/frame (2.3.6: 1.44) | [rtx-8](rtx-8-accelerated-desktop.md) |
| UPG-3b | 10-24 | 2.5.4, WindowServer with `NVMTL_SURFIN_UPLOAD=cpu` | does the 2.5.1 copy-engine surface upload (#296) cause the blinks? | inconclusive: blinks stay; env not visible in WindowServer | [rtx-8](rtx-8-accelerated-desktop.md) |
| UPG-4 | 10-24 | 2.5.4 + NVAccel `b56b0440` (accel-0004) | keep up to 3 one-colour frames in a row off the panel (skip the flip) | **no effect on the blinks**: held 3 (one boot run); the blinks are not one-colour frames | [rtx-8](rtx-8-accelerated-desktop.md) |
| UPG-5 | 10-29 | nullmoth 2.6.4 + NVRM `3d9325f1`, NVAccel `b8c1df32`, NMIntelFB `241aff3d` kept | upgrade 2.5.4 → 2.6.4 (NvGfx copy/drag fixes in 2.6.3): do the blinks and the 2.4 ms/frame copy change? | **still blinks** (Lukas, first boot); counters not read | [rtx-8](rtx-8-accelerated-desktop.md) |
| XE-0 | 10-29 | WhateverXe Graphics 0.3.2 pkg + nmx-wex gate | install the pkg (replaces NootedGreen's stack), GPU-only boot: does NMIntelFB keep the iGPU? | **works**: TGL kexts in the AuxKC but idle, NMIntelFB owns the iGPU | [wex-1](wex-1.md) |
| XE-1 | 10-29 | WhateverXe `e92b65b0`, AMFIPass Mod `2d36aeca` | `efi.sh wex`: Apple's TGL driver on the Iris Xe via WhateverXe, one boot | **framebuffer starts, accelerator fails**: WEX's register prerequisites refuse (no Metal device) | [wex-1](wex-1.md) |
| XE-2 | 10-29 | as XE-1 | same boot, registry root + IGPU saved at 35 s: which WEX prerequisite fails? | **sameProvider**: WEX refuses Apple's FB start (eDP boot handoff `NotReady`), controller drops off the IGPU; DVMT fine | [wex-1](wex-1.md) |
| XE-3 | 10-29 | WhateverXe `ab6f9989` (built here, wex-0001 diag) | XE-2 with a bit per failed eDP handoff condition | **0x20001**: the eDP port fails `display13SSTPort` before any AUX step | [wex-1](wex-1.md) |
| XE-4 | 10-29 | WhateverXe `fdc5b254` (wex-0001 + 0002) | XE-3 plus a bit per failed SST port condition | **0x102000**: only the port mode (`+0x550`) fails; SST hooks ready | [wex-1](wex-1.md) |

Adding a test: one row here, the entry at the end of the current phase file (start a new phase file when the goal
changes), then [../status.md](../status.md).
| XE-5 | 10-29 | WhateverXe `d080f93b` (wex-0001..0003) | boot handoff accepts mode 0 on the combo eDP port; mode recorded | **Metal works on the Iris Xe**, panel black: dual-output CDCLK set fails (gate busy), clock faulted, every SST modeset `NotReady` | [wex-1](wex-1.md) |
| XE-6 | 10-29 | WhateverXe `94698a29` (wex-0001..0004) | cold dual-output clock set (CDCLK stopped, no pipe) falls back to the single path | **works: accelerated desktop on the Iris Xe** (Metal, IntelAccelerator, panel lit at 60 Hz) | [wex-1](wex-1.md) |
| XE-7 | 10-29 | as XE-6, `efi.sh wexrtx` | the hybrid: nullmoth's NVIDIA driver on (headless), NMIntelFB off | **works**: panel on the Iris Xe, RTX headless with Metal 3; compute runs correctly on both GPUs | [wex-1](wex-1.md) |
| XE-8 | 10-29 | as XE-7, `efi.sh wexrtx-keep` | hybrid kept; SSDT-PNLF (brightness); `ondemand.sh on` (no app opens the RTX, so no infinite boost) | works: brightness, no NVK holders, clean kernel log | [wex-1](wex-1.md) |
| XE-9 | 10-29 | XE-8 kept; XE-9b one boot `-nvoff` | battery draw idle, hybrid vs RTX without driver (`tools/hybrid/power.sh`) | pending | [wex-1](wex-1.md) |
| XE-10 | 10-30 | XE-8 + `ondemand.sh noboost` | `BOOST=0` in nvrm610.conf: an app on the RTX (Safari) no longer pins it at max clocks | in use since 10-30, no complaint; superseded by 2.9's per-burst boost (UPG-6) | [wex-1](wex-1.md) |
| UPG-6 | 11-12 | XE-8 hybrid, nullmoth 2.9 release (NVRM `c1d62ff7`, NVAccel `b298771e`), no patches of ours | nullmoth 2.6.4 → 2.9 (NVIDIA 620), per-burst boost instead of `BOOST=0` | fail: black screen after the login-window WindowServer restart (wsreset); Intel FB0 "has no memory" | [wex-1](wex-1.md) |
| UPG-6b | 11-12 | UPG-6 | `/Library/NullMoth/no-wsreset` (no WindowServer restart at the login window) | pass: desktop stays up, Roblox on the RTX | [wex-1](wex-1.md) |
| XE-11 | 11-12 | UPG-6b | WhateverXe 0.6.1 → 0.8.2 (our `96545d6d`, wex 0.8.2/0001..0005) + Graphics 0.3.2 → 0.4.3 | pass, kept (`wexrtx-keep`): no FB0 errors, no panic; boot-once job broken by our efi.sh, fixed | [wex-1](wex-1.md) |
| TAHOE-0 | 11-12 | XE-11 | readiness for Tahoe 26.7.3: space, backup, PCCI patches vs Tahoe kernel (`tools/tahoe/`), Wi-Fi Tahoe build `3b22cfa5` | blocked: 22 GB free, no backup, installer not downloaded | [tahoe-1](tahoe-1.md) |
| TAHOE-0b | 11-12 | TAHOE-0 | 92 GB freed; no backup disk → Tahoe goes on a separate APFS volume (`tahoe.sh volume`) | ready except installer + kernel check | [tahoe-1](tahoe-1.md) |
| TAHOE-2 | 11-13 | TAHOE-1a | Wi-Fi on Tahoe: install guard fixed (try 1); driver in the aux KC but off on `-nvoff` (try 2) → `NVOFF=0 efi.sh plain` | passed: Wi-Fi works on Tahoe | [tahoe-1](tahoe-1.md) |
| TAHOE-3 | 11-13 | TAHOE-2 | WhateverXe 0.8.2 + Graphics 0.4.3 on Tahoe (`wex-install.sh`, `efi.sh wexrtx` once, no `-nvoff`) | pass: Metal on the Iris Xe | [tahoe-1](tahoe-1.md) |
| TAHOE-4 | 11-13 | TAHOE-3 | nullmoth 2.9 release (+ NMXAudio on 26) inside Tahoe, `ondemand.sh on`, `efi.sh wexrtx` once | not run: Lukas stays on Sequoia; Tahoe removed (`tahoe.sh remove`) | [tahoe-1](tahoe-1.md) |
| TAHOE-X | 11-13 | TAHOE-3 | remove the Tahoe volume, installer and Darwin 25 PCCI patches; back to the daily Sequoia hybrid | pending (Lukas runs it) | [tahoe-1](tahoe-1.md) |
| XE-12 | 11-13 | XE-11 | display override with `display-refresh-rate-policy` = 1 for panel `30e4:0742` (`tools/hybrid/refresh.sh`) | probe pass (144 Hz on the Iris Xe); menu after reboot pending | [wex-1](wex-1.md) |
| XE-13 | 11-13 | XE-12 | boot-args: `revpatch=sbvmm` (no cpuname), no `-vi2c-force-polling`; `refresh.sh set 144`; powermetrics baseline | Settings fixed; touchpad dead without polling (arg restored); latency unchanged | [wex-1](wex-1.md) |
| LAT-4 | 11-14 | XE-13 | `-disablegfxpreemption` (WEX_EXTRA) | worse: submit wait max 25-31 ms (was 14-18); preemption helps; undone | [wex-1](wex-1.md) |
| LAT-8 | 11-14 | XE-13 | WhateverXe `8dfa6775` + `-wex-objpreempt` (object-level preemption on), one boot | better: max 6-10 ms (was 14-18); no GPU reset; soak pending | [wex-1](wex-1.md) |
| LAT-5 | 11-14 | LAT-8 | WhateverXe `fa17909c` + `wexdev` property `PreemptionTimerIntervalUS=500` | worse: three busy apps max 42-72 ms (LAT-8 08:24: 20-24); LAT-8 control under same load next | [wex-1](wex-1.md) |
| LAT-12 | 11-14 | LAT-5 boot | Claude 2 and 3 restarted with `--disable-gpu --disable-gpu-compositing` (`claude-gpu.sh off`) | **dropped** by Lukas before running: no CPU drawing | [wex-1](wex-1.md) |
| NMH-1 | 11-14 | LAT-8 daily + nullmoth 3.0 (NVRM `ba6184e9`, NVAccel `d4ced924`, NMIntelFB `4b8afbcf`) | RTX-only for one boot through nullmoth's own hybrid path, `nmhybrid=1` (copy) | **fail**: boot hung after the kexts were allowed, no NVRM/NVAccel/NMIntelFB line, no panic; daily config came back by itself | [wex-1](wex-1.md) |
| LAT-13 | 11-14 | current boot | `Claude` and `Claude Helper` added to `nvmtl-allow.txt` (`ondemand.sh add`): all three Claude apps render on the RTX | prepared | [wex-1](wex-1.md) |
| XE-14 | 11-22 | WhateverXe `29a78c34` | LAT-8 + `-wex-noccs` (Apple's `EnableMultiContext` read as 0: compute off the CCS, #163), one boot | prepared; baseline 11-22 invalid (CPU busy) | [wex-1](wex-1.md) |
| XE-15 | 11-22 | WhateverXe `94731d44` | LAT-8 + XE-14 rebased on WhateverXe 0.8.3 (upstream covers our 0003/0004) | built, 221 tests pass; after XE-14 | [wex-1](wex-1.md) |
| XE-16 | 11-22 | — | #182 A7A8 144 Hz fixes | dropped: our native FB already does 144 Hz, CDCLK has room | [wex-1](wex-1.md) |
| XE-14 | 11-22 | WhateverXe `29a78c34` | result of the 13:37 boot | **no effect**: `WhateverXeNoCCS` 1,0 (key found, lookup window too short); no hang this boot | [wex-1](wex-1.md) |
| XE-14b | 11-22 | WhateverXe `b2bb8e95` | XE-14 with the lookup window +1 (skmaiti `bd5940e`), one boot | prepared | [wex-1](wex-1.md) |
| XE-14b | 11-22 | WhateverXe `b2bb8e95` | result of the 13:51 boot | knob works (1,1, `Multi-Context ... Disabled!`), no hang yet; latency run invalid (load 16.6 just after boot) | [wex-1](wex-1.md) |
| XE-14b | 11-22 | WhateverXe `b2bb8e95` | latency 8 min after boot, load 2.3 | no hang; kernel->gpu p50 ~0.5 ms but max 28-40 ms (LAT-8a 7.3-7.5); daily control run pending | [wex-1](wex-1.md) |
| XE-14b | 11-22 | WhateverXe `b2bb8e95` | control: daily boot, same load | daily p50 6-20 ms against XE-14b ~0.5 ms; max about equal (23-35 against 28-40); **keep XE-14b** | [wex-1](wex-1.md) |
| LAT-14 | 11-22 | XE-14b boot | `Claude`/`Claude Helper` off the RTX list (LAT-13 undone), Chromium on the Iris Xe | prepared | [wex-1](wex-1.md) |
| LAT-14 | 11-22 | XE-14b boot | result: Claude off the RTX | no change for the probe (p50 ~0.5, max 29-38 ms); panel found at 60 Hz, 144 Hz run next | [wex-1](wex-1.md) |
| LAT-15 | 11-22 | XE-14b boot | 144 Hz; `xe-lattest render`; `gpu-top.sh` | 144 Hz no change; render probe p50 up to 39-60 ms; **Claude gpu-process ~91 % of the Iris Xe**, WindowServer 0.1 % | [wex-1](wex-1.md) |
| LAT-15 | 11-22 | XE-14b boot | Claude chat wallpaper off | **Claude gpu-process 93 % → 0.1 %**: the wallpaper was the load | [wex-1](wex-1.md) |
| XE-15c | 11-22 | WhateverXe `8516faf3` | XE-15b + #176 host-RPS governor (upstream RC6 variant), `-wex-hostrps-max` knob | built, 222 tests pass; baseline: answer pinned at RP0 1400 MHz, **RC6 never entered** (counter frozen) | [wex-1](wex-1.md) |
| XE-15 | 11-22 | WhateverXe `8516faf3`, `-wex-hostrps-max` | 0.8.3, governor off; Claude hidden, wallpaper off | boots, no hang; **kernel->gpu max 0.2-2 ms** (was 28-40); not yet attributed (wallpaper also off) | [wex-1](wex-1.md) |
| XE-15 | 11-22 | same boot | Claude visible, wallpaper off | **kernel->gpu max 0.2-2 ms**, same as hidden | [wex-1](wex-1.md) |
| CPU-1 | 11-22 | XE-15 daily | `cpu-study.sh base`: idle, 1 and 12 threads, powermetrics | **package 0 % in every PC state at idle, 11.7 W**; 12 threads at **2.18 GHz / 19 W** (no turbo); 1 thread peaks 3.6 GHz in bursts | [wxe study](../research/wxe-study-2026-11-22.md) |
| AGPM-1 | 11-22 | XE-15 daily + `AGPMNoRC.kext` | AGPM IGPU profile without `RCxControl`/`CPGControl` | **GT RC6 0 → 99 %** (91 % at 5 min); idle package **11.7 → 6.6 W**, ~51 % PC2; 12 threads 25.5 → 27.8 GHz-equiv at 15.9 W, still no turbo | [wxe study](../research/wxe-study-2026-11-22.md) |
| AGPM-1b | 11-22 | same boot, 13 min uptime, load 1.6 | `agpm.sh check 2` | **RC6 still 73-90 %**; idle package 7.3 W, PC2 only ~2 %; 1 thread 2.82 GHz avg; 12 threads 26.7 GHz-equiv at 18.8 W (no turbo) | [wxe study](../research/wxe-study-2026-11-22.md) |
| EPP-1 | 11-22 | AGPM-1 boot, load 4.3 | `epp.sh 1`: sweep `machdep.xcpm.epp_override` | **the kernel refuses the write**: `oid 'machdep.xcpm.epp_override' is read only`; as booted 1 thread 2.90 GHz, 12 threads 27.3 GHz-equiv at 18.0 W | [wxe study](../research/wxe-study-2026-11-22.md) |
| CPUFRIEND-1 | 11-22 | daily (XE-15 + AGPMNoRC) + CPUFriend 1.3.0 | `cpufriend.sh arm`: board-id vectors with `epp` 0x80 → 0x20 only (1 byte per vector, dry-run checked) | built, booted 19:56 | [wxe study](../research/wxe-study-2026-11-22.md) |
| CPUFRIEND-1 | 11-22 | same, 3 min uptime, load 3.1 | `cpufriend.sh check 1` | CPUFriend 1.3.0 loaded, `cf-frequency-data` on 12 CPUs; **no gain**: 1 thread 2.36 GHz, 12 threads 23.6 GHz-equiv at 17.5 W; **no CPU ever above 3600 MHz in any run** | [wxe study](../research/wxe-study-2026-11-22.md) |
| CPUFRIEND-2 | 11-22 | daily (XE-15 + AGPMNoRC) + CPUFriend | `HWP=off cpufriend.sh arm`: `hwp` on → off in the vectors, epp untouched (2 bytes per vector, dry-run checked) | built, booted 20:05 | [wxe study](../research/wxe-study-2026-11-22.md) |
| CPUFRIEND-2 | 11-22 | same, 3 min uptime, load 5.5 | `cpufriend.sh check 2` | **P-cores 4.5 GHz all-core, E-cores 3.4 GHz**: 12 threads **45.4 GHz-equiv** (was 23.6-27.8) at 35.3 W; 1 thread **4.45 GHz** avg (was 2.4-2.9); max 4567 MHz; idle worse, 10.8 W (sysfreq 2.2 GHz); RC6 75-89 % | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-0 | 11-22 | daily (XE-15 + AGPMNoRC + CPUFriend hwp off) + `SYSREPORT=1` | `cpufriend.sh arm` one boot, `rtd3.sh acpi` | built: dump the ACPI tables to find the RTX power resource for nullmoth `nvrtd3res` | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-0 | 11-22 | same, boot 20:27 | `rtd3.sh acpi` | **found it**: `PowerResource PXP_` (`_STA`/`_ON_`/`_OFF`, NVIDIA GC6/L23 sequence, no `_OSI`) in `Scope \_SB.PC00.PEG0` of SSDT-12; PEG0's `_PR0`/`_PR3` are Methods returning `PXP_` (why the Name-only scan missed them) | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-1 | 11-22 | daily (XE-15 + AGPMNoRC + CPUFriend hwp off) + `nvrtd3=1 nvrtd3res=\_SB.PC00.PEG0.PXP_` | `rtd3.sh arm` one boot; `rtd3.sh check base` before (daily), `check off` / `check wake` after | built: RTX in D3cold when no ondemand app uses it? | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-1 | 11-22 | same, boot 20:38 | `rtd3.sh check off` | **`_OFF` refused**: `RTD3 \_SB.PC00.PEG0.PXP_._OFF -> 0xe00002c2` (kIOReturnBadArgument) 64 s after arming, "power-off failed, GPU resumed and left on"; RTX answered on resume (PMC_BOOT_0 `0xb77000a1`); no AppleACPIPlatform error; draw 32.9 W (base 23.6 W, retries every 60 s) | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-2 | 11-22 | daily + `nvrtd3=1 nvrtd3res=\_SB.PC00.PEG0.NXPR` + `SSDT-NXRTD3.aml` | `rtd3.sh arm` one boot (`RTD3_AML=1`; `DIRECT=1` = RTD3-1) | built: wrapper power resource `NXPR` whose methods call `PXP_` and `Return (One)`; tests whether a no-return method is what macOS rejects | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-2 | 11-22 | same, boot 20:48 | `rtd3.sh check off2` (log read directly) | **same refusal**: `RTD3 \_SB.PC00.PEG0.NXPR._OFF -> 0xe00002c2` every 60 s (sleep #1, #2), GPU resumed each time. H1 (no return value) ruled out. Cause found by disassembling AppleACPIPlatform: `evaluateObject` refuses any name longer than 4 characters | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-3 | 11-22 | daily + patched NVRM `986b14bc` + `SSDT-NXRTD3.aml` (`\_SB.PC00.NXOF`/`NXO_` → `PXP_._OFF`/`_ON_`) + `nvrtd3=1 nvrtd3res=\_SB.PC00` | `rtd3.sh arm` (builds and installs the NVRM, aux collection, one boot of the config) | built: does `NXOF -> 0x0` power the RTX off? | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-3 | 11-22 | same, boot 20:59 | `rtd3.sh check off3` / `check wake3` (log read directly) | **off works, on loses the RTX**: `RTD3 NXOF -> 0x0`, "GPU powered off after 60 s idle" (21:01:04); Chrome at 21:05:02.870: `RTD3 NXO -> 0x0` in the same millisecond, then "config space answers vendor 0xffff", RM RESUME `0xf`, GPU LOST until reboot. Draw while off 26.0 W (base 23.6 W, not comparable: 5 min uptime, load 2.9) | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-4 | 11-22 | RTD3-3 + `NXO_` fallback (SSDT-NXRTD3 405 bytes, `e31e1f30`) | `rtd3.sh arm` one boot, then `check off4` / `check wake4` | built: if `PEGP.NVID` is not `0x10de` after `PXP_._ON_`, `NXO_` runs PON_, L23D and the rest of `_ON_`'s power-up itself; does Chrome get the RTX back? | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-4 | 11-22 | same, boot 21:14 | log read directly (`check off4` hung at sudo) | **off and on both work**: `NXOF -> 0x0` at 21:16:07 (60 s idle); Chrome at 21:21:18.210 `NXO -> 0x0`, BARs read 0 (fresh from reset, NVRM restored them, 1 fix-up), `PMC_BOOT_0 = 0xb77000a1`, RM RESUME `0x0` in 844 ms, "powered on for a client". Draw while off 25.4 W over 60 s (6 min uptime, load 2.0; base 23.6 W) | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-4 | 11-22 | same boot, Chrome closed at ~21:22:40 | log + battery read directly | **second cycle works**: `NXOF -> 0x0` at 21:23:40 (60 s after the last client). Same-boot draw, unplugged, brightness unchanged: RTX on, no clients 29.7-30.9 W (21:22:55-21:24:05) → RTX off 25.3-25.5 W (21:24:09-21:25:14), about -5.5 W; the battery value updates every ~20 s, so few distinct samples | [wxe study](../research/wxe-study-2026-11-22.md) |
| RTD3-4 | 11-22 | keep | `sudo bash tools/hybrid/rtd3.sh keep` | **kept as daily**: NVRM `986b14bc`, aux collection rebuilt, hwp off in the 3 vectors, boot-args end in `nvrtd3=1 nvrtd3res=\_SB.PC00`; first keep boot not yet checked | [wxe study](../research/wxe-study-2026-11-22.md) |
| FENCE-0 | 11-22 | RTD3-4 keep boot, no change | `xe-lattest event` x2 + `render` (new shared-event mode) | **#130 stall absent**: 2700 completions, 0 over 50 ms, max 3.3 ms; `wexfencepoll` not built | [wex-1](wex-1.md) |
| MCE-1 | 12-08 | daily (RTD3-4 keep) | `sudo HWP=on bash tools/hybrid/rtd3.sh keep`: stock `hwp` in the vectors, nothing else changed | built: do the machine-check panics of 12-06/12-07 stop with HWP back on? | [health 12-08](../research/health-2026-12-08.md) |
| MCE-1 | 12-08 | keep boot 10:03, check at 10:05 (load 62, boot storm) | `cpufriend.sh check mce1` | **hwp on in effect**: CPUFriend 1.3.0 loaded, `cf-frequency-data` on 12 CPUs, 12 threads 11.7-19.6 GHz-equiv (hwp off gave 45.4), 15-19 W; numbers taken under boot load. Watching for machine checks for a week | [health 12-08](../research/health-2026-12-08.md) |
