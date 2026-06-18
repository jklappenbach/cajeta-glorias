# Glorias

**Glorias** is a proof-of-concept graphics **engine** for the [Cajeta](https://github.com/jklappenbach/cajeta)
language, built on top of the `cajeta.gpu.gfx` graphics-primitive layer.

It is the *opinionated* counterpart to stdlib gfx. Per the gfx spec
(`documents/cajeta-gfx/cajeta-gfx-spec.md` in the Cajeta repo), Cajeta's standard
library ships only **opinion-free graphics primitives** — the rasterization / ray-tracing
pipeline, BRDF lobes, a software rasterizer, virtual texturing, camera/cull, and a *minimal*
render-graph. Everything that encodes *how an engine is built* lives **here**, outside stdlib:

- the frame **scheduler** — transient-resource aliasing, memory-budget packing, async-compute policy;
- a concrete **renderer** — a forward/deferred path + a PBR material model;
- the **scene** model;
- consumer conveniences — e.g. a 2-D `Canvas` (sprites + text).

> **The name.** A *gloria* is an atmospheric-optics phenomenon — concentric rings of light
> around a shadow (a light/graphics phenomenon). *Glorias* are also a traditional Mexican
> confection made *from* **cajeta** (goat-milk caramel) + pecans — an engine built *from
> Cajeta*, mirroring the candy built from cajeta. Sibling to **canela** (cinnamon), the
> virtual-geometry layer.

## Status

**v0.1 — skeleton.** A working multi-module workspace (library + executable) that builds
against `cajeta.lang` only and prints a stub frame loop. The render loop grows into a real
swapchain-present loop driven by the render graph as the `cajeta.gpu.gfx` primitives land.

## Layout

```
cajeta-glorias/
├── cajeta.json          workspace root (members: engine, app)
├── engine/              the engine LIBRARY (.cja)  — dev.cajeta.glorias.engine
│   ├── cajeta.json
│   └── src/main/cajeta/dev/cajeta/glorias/engine/{Engine,Renderer}.cajeta
└── app/                 the sample EXECUTABLE      — dev.cajeta.glorias.app
    ├── cajeta.json
    └── src/main/cajeta/dev/cajeta/glorias/app/Main.cajeta
```

A **library** member has no `build.entry-method` (it emits a reusable `.cja` archive); the
**executable** member declares one and links the library.

## Build & run

Requires the Cajeta toolchain (`cajeta` / the buildtool) on `PATH`.

```sh
cajeta build            # workspace: builds engine (.cja) then app
cajeta run -p app       # build + run the sample executable
cajeta test -p engine   # engine unit tests
```

Expected output:

```
Glorias v0.1 — PoC graphics engine on cajeta.gpu.gfx
[glorias] engine 'glorias' starting
[glorias] frame 0 — render-graph stub
[glorias] frame 1 — render-graph stub
[glorias] frame 2 — render-graph stub
[glorias] engine stopped
[glorias] done
```

## Relationship to Cajeta

| Layer | Where | Opinion? |
|---|---|---|
| `cajeta.gpu` / `cajeta.math` / `cajeta.gpu.splat` | Cajeta stdlib | foundation, none |
| `cajeta.gpu.gfx` | Cajeta stdlib | graphics primitives, none |
| **Glorias** | **this repo** | **the engine — all the opinions** |

## License

MIT © 2026 Julian Klappenbach. See [LICENSE](LICENSE).
