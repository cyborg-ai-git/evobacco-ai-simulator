# EvoBacco AI

[Open the vineyard simulator](https://cyborg-ai-git.github.io/evobacco-ai-simulator/)

Drive the tracked grape harvester between the vines. Select **Simulate** to follow a Pinot harvest from the first cut to the last delivery. Select **Director** for the animated camera cuts from the Blender scene, **Cutter** to watch the cutting head and cradle, or **Crate** to watch the bunches settle.

## Controls

| Input | Action |
| --- | --- |
| W / S or up / down | Drive forward or reverse in manual mode |
| A / D or left / right | Steer the tracks |
| Hold the on-screen arrows | Drive using a pointer or touch |
| Space | Start, pause or resume the sequence |
| Escape or E-stop | Inhibit simulated motion. Release the stop before resuming |
| Reset | Restore the vines, load, battery and manual starting pose |
| Drag / right drag | Orbit / pan |
| Wheel or pinch / double click | Zoom / restore camera |
| F | Front view |

Use **Targets** for grape IDs and **Route** for the programmed path. Green marks the next bunch. The telemetry panel includes wet and dry ground, track speeds, progress and an estimate of the crate load. Playback runs from 1× to 10×.

## Scope

The public browser build requires WebGL 2 and WebAssembly. It has no robot transport or operator credentials. The separate operator console uses EPQB.

The automatic demonstration uses a measured animation sequence from the EvoBacco AI vineyard model. It retraces any manual drive to the row entry, then follows 30 designated bunches and 15 unloading cycles. The remaining vines are scenery. Cutting is gated by model alignment. Tray contacts, vehicle response, energy and mass are approximations for visualization. Actual field performance and actuator safety require hardware validation.

## Credits and license

EvoBacco AI by Cyborg AI. [CC BY-NC-ND 4.0 International](LICENSE.txt) applies to the original simulator materials. Third-party components retain their own licenses. The web renderer uses the scene’s original studio panorama, display artwork and sampled material parameters. Reflections, transparent surfaces, grape deformations and shadows are real-time approximations. The ground uses [Dry Mud Field 001](https://polyhaven.com/a/dry_mud_field_001) from Poly Haven (CC0). Built with [egui](https://github.com/emilk/egui) and [wasm-bindgen](https://github.com/wasm-bindgen/wasm-bindgen).
