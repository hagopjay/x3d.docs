# Keeping the X3D viewers in step

x3d.loom is the source of truth for the engines in [x3d.threejs](https://github.com/hagopjay/x3d.threejs) and [x3d.babylonjs](https://github.com/hagopjay/x3d.babylonjs).
The procedure and the script are in `x3d.loom/viewer-sync/`.

## What changed in December 2026

| Capability | x3d.threejs | x3d.babylonjs |
|---|---|---|
| `Inline` of `.x3d` | had it | new |
| `Inline` of `.glb` / `.gltf` | new | new |
| `Sound` with `AudioClip` | had it | new |
| Looping `AudioClip` with no `startTime` starts at load | new | new |
| Audio resumes on the first click, tap or key | new | new |

The acceptance scene was the Winter Market: 96 `Inline` models and 3 music loops, loaded by a page that holds only the viewer element.

Not covered: glTF animations in an `Inline` are not played, and in Babylon a `TouchSensor` does not pick glTF meshes.

## Embedding

`<x3d-babylon>` loads Babylon's glTF loader from `vendor/` next to its script, only when a scene needs it. Deploy `x3d-babylon.js` together with that `vendor/` folder.
