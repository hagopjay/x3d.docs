# Cesium Twin: a geo-placed X3D held to CesiumJS

**What it is (28 Nov 2026).** X3D places a model on the Earth with `GeoLocation`; 3D Tiles does it with a root `transform`. x3d.loom `x3d.geo/cesium-leg` writes the second from the first (X3D → glb by Blender 5.3 with x3d-blender-io → 3D Tiles 1.1, root transform = WGS84 east-north-up frame at the geoCoords, ellipsoidal height) and then asks CesiumJS itself where it drew the roof. The model is HagopJay's Confluence studio (IFC4, via the IFC loop), at a **demonstration** placement on the Virginia Tech Drillfield (37.2284, -80.4234, 592.4 m); it is not a real building there. Demo page: x3d.demo `docs/demos/cesium-twin/v1/`.

| finding | grade |
|---|---|
| Placed X3D: x3d_mcp `validate_xml` 0 errors, 0 warnings. Tileset: 3d-tiles-validator 0.6.1 0 errors, 0 warnings | C |
| 121 vertical rays at the roof, Python (from the X3D and glb only) vs CesiumJS 1.147.0 `sampleHeightMostDetailed`: 45 of 45 hits agree, 0 extra, worst 0.34 mm | C |
| Our ENU frame vs Cesium's `Transforms.eastNorthUpToFixedFrame`: 2.4e-7 largest element difference | C |
| Three planted tilesets (lat/lon swap, glTF y-up read as z-up, +33 m height) **all pass the validator** with 0 errors and are all caught by the runtime check: 0 of 45 hit, 41 of 45 wrong, 33.00 m off | C |
| `sampleHeightMostDetailed` samples the globe too: with the ellipsoid shown, 76 points off the roof came back as hits | C |
| The geotiling v1 region terrain (z11 near the site) sits 0.7 to 2.3 m above the building's floor, so up close it hides a correctly placed building; the page hides that layer near the building | C here, S elsewhere |

Rig: Playwright Chromium 158 headless, ANGLE on SwiftShader, offline (no Cesium ion, no imagery, ellipsoid terrain while measuring). Not tested: a real GPU, Cesium ion terrain, Google Photorealistic 3D Tiles (their terms forbid caching), Bonsai or Revit models, X_ITE's own `GeoLocation` draw at the same points.

**The lesson for the flywheel.** A schema validator checks a tileset's form, not where it puts the model. All three wrong tilesets were valid. Only a runtime asked "where is the surface?" at known points tells them apart (LOOM-v1 failure modes 583 to 585).
