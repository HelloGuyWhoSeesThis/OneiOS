# vivo V50 Lite 5G (`V2440`, MediaTek `MT6835` / Dimensity 6300)

Record created: 2026-12-12.

## Facts (Verified vs Inferred)

- **Model / Codename**: `V2440` `[F]`
- **SoC**: MediaTek `MT6835` (Dimensity 6300) `[F]`
  - Topology: 2 × Cortex-A76 @ 2.4 GHz + 6 × Cortex-A55 @ 2.0 GHz `[F]`
  - Architecture: ARMv8.0 (no PAC/LSE) `[F]`
- **RAM**: ~12 GB `[F]`
- **GPU**: ARM Mali-G57 MC2 `[F]`
  - `/dev/mali0` (kbase) + `/dev/dri/card0` owned by `system:system` `[F]`
  - GLES driver: `"OpenGL ES 3.2 v1.r38p1"` `[F]`
  - Frame test: off-screen render & readback passed (`[131,58,66,255]` center) `[F]`
  - **Host 3D status**: **None** `[F]`. `drm2kgsl` requires Qualcomm KGSL (`/dev/kgsl-3d0`); `gpu3d_amdgpu` requires Samsung Exynos AMDGPU (`/dev/dri/renderD128`). Mali has no host 3D backend in OneiOS. Boot **must** use `gpu=2d` (CPU compositor).
- **Bootloader**: Locked `[F]`
  - Root: Temporary DFRoot + KazeSU (`adb shell su` path) `[F]`
  - Persistence rule: Reboot restores stock Android completely `[F]`
- **Display**: 1080 × 2392 @ 120 Hz panel `[I]` (retail specification; DRM modes unread)
  - Guest frame fallback: 720 × 1594 @ 2x, 60 Hz `[U]`

## OneiOS Configuration (`HostDevice` Row)

```rust
HostDevice {
    name: "vivo-v50-lite-5g",
    label: "vivo V50 Lite 5G (V2440, MT6835)",
    models: &["V2440"],
    devices: &["V2440"],
    socs: &["MT6835"],
    platforms: &["mt6835"],
    config: &[
        "gpu=2d",
        "session-mode=hosted",
        "panel-fallback=1080x2392@120",
        "width=720",
        "height=1594",
        "scale=2",
        "hz=60",
        "return-graceful-ms=4000",
        "astc=0",
        "hw-backend=treble",
        "hw-backend-fallback=1",
        "ram-session-reserve=2048M",
        "sensors-hz=20",
    ],
    env: &[],
    takeover: false,
}
```

## First Non-Samsung Non-Qualcomm Port

This is the **first MediaTek Dimensity** device and **first Mali GPU** device added to OneiOS. It establishes:
1. `gpu=2d` fallback path for Mali / non-KGSL non-AMDGPU hosts.
2. `hw-backend=treble` with `hw-backend-fallback=1` for non-Samsung Treble HALs.
3. Lock-safe hosted session mode (`session-mode=hosted`, `takeover: false`).

## References

- Implementation plan: `docs/plan-ios-boot-v2440.md` (viOS repo)
- Host row: `runtime/bridges/hw/host_device.rs` (OneiOS fork)
- CLI mirror: `tools/oneios-tool/crates/oneios-phone/src/host.rs` (OneiOS fork)
- Profile: `profiles/host-vivo-v50-lite-5g-mt6835.toml` (OneiOS fork)
