---
title: 'Introducing @moeru/three-mmd, modern MMD support for Three.js'
date: 2026-12-31
author: 藍+85CD
tags:
  - Announcements
metas:
  description: Modern MMD support for Three.js with WebGPU and worker physics.
---

Three.js removed `MMDLoader` and `MMDAnimationHelper` from its addons after r171. When we needed MMD characters for [Project AIRI](https://github.com/moeru-ai/airi), we wanted something lightweight that works like native Three.js (`>= 0.187.0`): standard `SkinnedMesh` objects, standard `AnimationClip` tracks, and opt-in physics you can move off the main thread.

**[three-mmd](https://github.com/moeru-ai/three-mmd)** is that library. The core package has no runtime dependencies besides `three` (~40 kB gzipped) and splits physics into separate opt-in plugins:

- [`@moeru/three-mmd`](https://www.npmjs.com/package/@moeru/three-mmd): PMX/PMD/VMD/VPD loaders, PMX runtime solvers, and WebGL/WebGPU toon materials.
- [`@moeru/three-mmd-physics-ammo`](https://www.npmjs.com/package/@moeru/three-mmd-physics-ammo): Bullet rigid-body physics on the main thread or in a Web Worker.
- [`@moeru/three-mmd-physics-springbone`](https://www.npmjs.com/package/@moeru/three-mmd-physics-springbone): Verlet spring bones derived directly from PMX rigid bodies and joints.

## Three.js-style API

If you already know Three.js loaders and `AnimationMixer`, there is almost nothing new to learn:

```ts
import { buildAnimation, MMDLoader, VMDLoader } from '@moeru/three-mmd'
import { AnimationMixer, Timer } from 'three'

const mmd = await new MMDLoader().loadAsync('/models/miku_v2.pmd')
const vmd = await new VMDLoader().loadAsync('/motions/wavefile_v2.vmd')
const mixer = new AnimationMixer(mmd.mesh)
const timer = new Timer()

mixer.clipAction(buildAnimation(vmd, mmd.mesh)).play()

const update = () => mmd.updateWithMixer(timer.getDelta(), mixer)
```

`mmd.mesh` is a regular `SkinnedMesh` and `buildAnimation()` returns a regular `AnimationClip`. Blending between idle, talk, and gesture animations uses `action.crossFadeTo()` directly.

Interactive apps that drive eye gaze, head tracking, or lip sync can write bone rotations and `mesh.morphTargetInfluences` right after `updateWithMixer()` each frame. Those writes win for rendering, and the next `updateWithMixer()` restores the animated pose first so overrides never leak into the next frame.

For multi-model playback with a VMD camera track and audio, `MMDAnimationManager` coordinates the mixers behind a single `manager.update(delta)` call. Static VPD poses load with `VPDLoader` and apply with `applyVPD(mmd, vpd)`.

Scaling and cleanup follow the same pattern: call `mmd.setScalar(scale)` to scale the model and its physics together, `mmd.warmupPhysics()` to settle hair and skirts before the first frame, and `mmd.dispose()` to terminate workers and release physics bodies, geometry, skeleton, materials, and deduplicated textures.

## PMX runtime and materials

Every PMX morph keeps its index in `mesh.morphTargetDictionary` and `mesh.morphTargetInfluences`:

```ts
const blink = mmd.mesh.morphTargetDictionary!['まばたき']
mmd.mesh.morphTargetInfluences![blink] = 1
```

Vertex, bone, material, UV, and group morphs all work through the same array, while only vertex-bearing morphs allocate GPU position attributes. The runtime also evaluates PMX IK chains (including VMD IK enable and visibility tracks), rotation and translation grants, fixed-axis bones, and SDEF skinning. PMX edge settings are attached to `material.userData.outlineParameters` so Three.js `OutlineEffect` works without extra wiring.

Materials are split by renderer so WebGPU and TSL never enter a WebGL-only bundle:

- `MMDToonMaterial` (`@moeru/three-mmd/materials/toon`) for `WebGLRenderer` (default).
- `MMDToonNodeMaterial` (`@moeru/three-mmd/materials/toon-node`) written in TSL for `WebGPURenderer` (`three/webgpu`).

Both accept the same Three.js-style material parameters for toon ramps, add/multiply sphere maps, material morphs, and SDEF skinning:

```ts
import { MMDLoader, MMDMaterialPlugin } from '@moeru/three-mmd'
import { MMDToonNodeMaterial } from '@moeru/three-mmd/materials/toon-node'
import { WebGPURenderer } from 'three/webgpu'

const renderer = new WebGPURenderer()
await renderer.init()

const loader = new MMDLoader().register(parser => new MMDMaterialPlugin(parser, {
  materialType: MMDToonNodeMaterial,
}))

const mmd = await loader.loadAsync('/models/miku_v2.pmd')
```

## Opt-in physics

Physics is never bundled unless you register a plugin on `MMDLoader`.

For full Bullet rigid-body parity, `@moeru/three-mmd-physics-ammo` provides `MMDAmmoPlugin` (main thread) and `MMDAmmoWorkerPlugin` (Web Worker):

```ts
import { MMDLoader } from '@moeru/three-mmd'
import { MMDAmmoWorkerPlugin } from '@moeru/three-mmd-physics-ammo'

const mmd = await new MMDLoader()
  .register(MMDAmmoWorkerPlugin)
  .loadAsync('/models/miku_v2.pmd')

mmd.warmupPhysics()
```

The worker backend uses `SharedArrayBuffer` when the page is cross-origin isolated and falls back to `Transferable` `postMessage` otherwise. The bundled Ammo runtime is lazy-loaded, keeping the main-thread entry around 6 kB gzipped so worker-only apps do not load ~2 MB of Bullet onto the main thread.

When you want an even smaller setup and do not need rigid-body-to-rigid-body contacts, `@moeru/three-mmd-physics-springbone` derives Verlet spring chains, damping, stiffness, swing limits, and sphere/capsule colliders directly from the PMX physics data with zero configuration. You can also supply a custom solver via `PhysicsService` and `createPhysicsPlugin()`.

## Comparison

Two other active libraries bring MMD to modern Three.js:

| | `@moeru/three-mmd` | [`@takahirox/three-mmd`](https://github.com/takahirox/three-mmd-loader) | [`@yohawing/three-mmd-loader`](https://github.com/yohawing/three-mmd-loader) |
| --- | --- | --- | --- |
| Primary goal | Lightweight Three.js-style runtime for playback and interactive characters | Restoration of r171 MMD addons on `WebGPURenderer` | High-fidelity MMD playback backed by `mmd-anim` (WASM) |
| Animation API | Standard `AnimationClip` + `AnimationMixer`, optional `MMDAnimationManager` | Classic `MMDAnimationHelper` | Custom `model.setAnimation()` / `model.update(seconds)` |
| Renderers | `WebGLRenderer` (`MMDToonMaterial`) and `WebGPURenderer` (`MMDToonNodeMaterial`) | `WebGPURenderer` (TSL) + `MMDOutlineEffect` | TSL toon shader (`WebGPU` / `WebGL`) |
| Physics | Opt-in plugins: Ammo (main thread or SAB/Transferable Worker) or SpringBone | `MMDPhysics` (global `Ammo`, optional Bullet WASM / Worker) | Pluggable `MmdPhysicsBackend` (custom Bullet default) |
| Extras | Per-frame pose overrides, lazy-loaded Ammo, `mmd.dispose()` | VPD export (`MMDExporter`), r171 subpath layout | QDEF, VMD light tracks, PMM / `.x` / `.vac` parsers |

Where `@moeru/three-mmd` is stronger: lightweight footprint with zero extra core dependencies, idiomatic Three.js API (`SkinnedMesh`, `AnimationMixer`, `MMDToonMaterial`), clean per-frame pose overrides, separate WebGL and WebGPU toon materials, and opt-in physics plugins including SpringBone and a lazy-loaded SAB Web Worker Ammo backend.

Where it still has gaps: it does not ship a standalone WebGPU `MMDOutlineEffect`, VPD export, QDEF skinning, VMD light tracks, or PMM / `.x` / `.vac` parsing yet.

## Try it

```bash
pnpm add three @moeru/three-mmd
pnpm add -D @types/three
```

Guides and API examples live at <https://three-mmd.moeru.ai>, and the source is at [`moeru-ai/three-mmd`](https://github.com/moeru-ai/three-mmd) under the MIT license.
