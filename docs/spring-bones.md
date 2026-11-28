# Spring bones as native X3D

**What it is (28 Nov 2026).** Spring bones give a rig secondary motion: hair, ponytails, tails, ears, cloth strips and antennae that follow the animation late and then settle. HagopJay owns a licence for a popular Unity spring-bone package. We read his copy only to learn what its parameters mean. We then wrote the behaviour again from scratch, in our own words and code, as two X3D 4.0 PROTOs, `SpringBoneChain` and `SpringBoneCollider`. No code, text or assets from the package are in any repository. There are three twin solvers (JS for X_ITE, Python for Blender, C# for Unity) and they share one golden trace. Sources: x3d.loom `x3d.springbone/` (spec, solver, witnesses). Demo page: x3d.demo `docs/demos/spring-bone/v1/` (Demo 87).

| finding | grade |
|---|---|
| Tuning by frequency and damping ratio is exact: the solver's samples equal the continuous damped oscillator to 3e-16 m over 10 s | C |
| The package's spring rule has a damping floor. At 2 Hz and 60 Hz nothing goes below ζ 0.104. Its default settings behave like 3.2 Hz at ζ 0.31. A force-style rule we added reaches any ζ. In X_ITE, asking for ζ 0.05 gave 0.105 | C |
| Rigid bones lose energy by themselves. A 30° pendulum with damping 0 keeps 48 % of its swing after 6 s at 60 Hz, and 83 % at 240 Hz | C |
| FIXED time is display-rate free: bitwise-identical state at 60, 120 and 240 fps. The package's per-frame mode disagrees by 71 mm | C |
| The tapered capsule is solved exactly: 2,000 points land on the surface to 1.5e-9 m. The usual shortcut misses by 10 mm | C |
| X_ITE 16.8.1 runs the PROTO the same as Node: a 300-frame SAI replay matches 6 of 6 state hashes | C |
| Python twin vs JS: 16 of 16 hashes. Blender 5.3 bake vs solver: 1.4e-7 m over 72 frames | C |
| C# twin vs JS | S until GitHub CI compiles and runs it (x3d.unity_io #2) |
| Daz Genesis 8 and 9 spring-bone names in `profiles/daz-genesis.json` | S, not checked on a real export |

Rig: Node 22.23.5; X_ITE 16.8.1 in headless Chromium 158 on SwiftShader; Blender 5.3.0 (bpy wheel); x3d_mcp `2943b78` with lxml 6.1.3 for the XSD checks. Not tested: a real GPU, other X3D browsers, Unity itself, Daz exports.

**The lesson for the flywheel.** Numbers that are copied from a rig carry their own meaning with them. "Damping 0.1" means something different at each frame rate and under each spring rule. Mapping them to hertz and damping ratio, and publishing the inverse map as an output, makes a rig's motion a claim that can be checked (LOOM-v1 failure modes 586 to 594).
