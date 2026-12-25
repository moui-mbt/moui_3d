# MoUI 3D

Out-of-tree home of the MoUI 3D addon. The workspace holds a renderer-neutral
3D scene and glTF core, the browser WebGPU provider, neutral physics and XR
contracts, the Rapier adapter, and the Web-only `three_d_viewer` example.

The main [MoUI](https://github.com/wzzc-dev/MoUI) repository no longer hosts
these modules; it keeps documentation pointers to this repository. The 3D
addon remains independent from MoUI's 2D `DrawCommand` protocol and from the
Native Skia mainline: it does not add 3D variants to the 2D draw contract.

The native WGPU 3D provider (`wzzc-dev/moui_3d_wgpu_renderer`) and the native
`three_d_viewer_native` / `three_d_physics_viewer` examples live in
[`moui-mbt/moui_wgpu`](https://github.com/moui-mbt/moui_wgpu). They are not part
of this workspace.

## Modules

| Module | Version | Targets | Role |
|---|---|---|---|
| `wzzc-dev/moui_3d` | `0.11.1` | native, wasm-gc, wasm | Scene math, glTF/GLB loading, scene graph, orbit camera, animation, renderer-neutral GPU packets, and the macOS/Web host surface ports |
| `wzzc-dev/moui_3d_web_renderer` | `0.2.2` | wasm-gc | WebGPU provider for the browser secondary canvas |
| `wzzc-dev/moui_3d_physics` | `0.11.1` | native, wasm-gc, wasm | Neutral 3D physics contracts |
| `wzzc-dev/moui_3d_physics_rapier` | `0.11.1` | native | Rapier-backed physics adapter |
| `wzzc-dev/moui_3d_xr` | `0.11.1` | native, wasm-gc, wasm | Neutral WebXR and OpenXR descriptor contracts |
| `examples/three_d_viewer` | `0.1.10` | wasm-gc | Web-only interactive cube and glTF viewer (app package + `web_wasm` entrypoint) |

Package namespaces stay `wzzc-dev/*`; only the GitHub repository moved to
`moui-mbt/moui_3d`. The example module is a workspace member but is not
published.

## Dependencies

Everything resolves from Mooncakes; a clean clone needs no sibling MoUI
checkout and no path override:

- `wzzc-dev/moui@0.11.3`
- `wzzc-dev/window@0.5.4-0.2.13`
- `wzzc-dev/moui_web_renderer@0.11.3` (Web viewer entrypoint)
- `Milky2018/moon_rapier@0.5.2` (Rapier adapter)

## Build and test

Run from this repository's root:

```sh
moon update
moon check --target native
moon check --target wasm-gc
moon fmt --check
moon test moui_3d --target native
moon test moui_3d_physics --target native
moon test moui_3d_physics_rapier --target native
moon test moui_3d_xr --target native
moon test examples/three_d_viewer/app --target native
moon test moui_3d --target wasm-gc
moon test moui_3d_physics --target wasm-gc
moon test moui_3d_xr --target wasm-gc
moon test moui_3d_web_renderer --target wasm-gc
moon test examples/three_d_viewer/app --target wasm-gc
moon check examples/three_d_viewer/web_wasm --target wasm-gc
```

CI runs the same checks on `ubuntu-24.04` and `macos-latest`. The macOS-only
`moui_3d/backend/macos` package is type-checked by the workspace check; its
AppKit/QuartzCore link is verified only on macOS. The Web viewer's browser
pixel evidence is not part of the blocking CI matrix.

## Docs

- [`docs/3d-capability-report.md`](docs/3d-capability-report.md) — implemented
  surface, evidence status, and outstanding product-readiness gates.
- [`docs/plans/active/3d-moui-viewer.md`](docs/plans/active/3d-moui-viewer.md)
  — the 0.1.10 breaking-release plan and phase notes.

## Migration note

This repository was created by replaying the history of `wzzc-dev/MoUI` main
(`b6faeee1f`, 2026-12-18) through `git filter-repo` with these paths only:
`moui_3d`, `moui_3d_web_renderer`, `moui_3d_physics`,
`moui_3d_physics_rapier`, `moui_3d_xr`, `examples/three_d_viewer`,
`docs/3d-capability-report.md`, and `docs/plans/active/3d-moui-viewer.md`.
The filtered tip is `50a513c` (MoUI 0.11.1); full pre-migration history remains
in the MoUI repository. Workspace manifests, CI, and this README were added on
top of the imported history.
