# OBrian: the 2026 El Niño in NOAA's own files, as plain X3D

**What it is (28 Nov 2026).** OBrian is the codename for every ocean and weather visualisation in this project, in memory of James J. O'Brien (1935 to 2016), Florida State University, founder of COAPS, called "Dr. El Niño" (name and dates as published by COAPS; not affiliated with or endorsed by FSU, COAPS or his family). v1 (x3d.STEM `studies/obrian/v1`, Demo 86 on the demo site) draws the El Niño now under way next to 1997-98, 2015-16 and the 2010-11 La Niña, from NOAA GODAS ocean temperature (0 to 300 m), ERSST v5, NCEP/NCAR winds and CPC indices, as one X3D 4.0 file per event: a `VolumeData` anomaly volume, the 20 °C thermocline surface, an equatorial section, an SST map, wind arrows and the Niño 3.4 box, animated by `TimeSensor` to `IntegerSequencer` to `Switch` ROUTEs and drawn by X_ITE 16.7.1.

| finding | grade |
|---|---|
| Oct 2026 Niño 3.4 anomaly is **+3.02 °C** (ERSST v5, base 2001 to 2020) and **+3.25 °C** (CPC OISST), the highest monthly value in both records (1950 on, 1982 on). CPC's 3-month ONI (Aug to Oct 2026 +2.46) is not yet above Dec 2015's +2.59 | C |
| Equatorial thermocline tilt (20 °C depth, west box minus east box): 7.4 m in Oct 2026, -2.0 m in Dec 1997, 66.3 m in Dec 2015, 170.8 m in the Dec 2010 La Niña, against a 2001 to 2020 normal of about 133 m | C |
| ERSST against CPC OISST over 538 months: r 0.987, RMS 0.153 °C; 3-month mean against CPC ONI over 920 months: r 0.975, RMS 0.27 °C | C |
| Blender 5.3 mesh scenes are valid X3D 4.0 (0 schema errors, 0 semantic errors); the page scenes fail on one known XSD gap: `containerField='transferFunction'` is refused (10 of 10 volumes in the 2026 scene) though the object model has the field and X_ITE 16.7.1 needs it. Upstream report held until December | C |
| The page's witnesses recompute from the scene on screen; one caught land cells drawn at 0 m depth (4.3 m off the builder) | C |
| x3d-blender-io 2.9.0 imports the mesh scenes and Cycles CPU (bpy 5.3.0) renders 1600x900 stills at 48 samples in about 110 to 120 s each | C |
| Frame rates, real-GPU behaviour, an independent oceanographer's review | S, not done |

**Rig for every number.** CPython 3.13.18, numpy 2.5.3, xarray 2026.9.0; x3d_mcp `validate_xml` and `semantic_diagnostics`; X_ITE 16.7.1 in headless Chromium on SwiftShader (software GL); bpy 5.3.0 with Cycles CPU. Anomalies use a 2001 to 2020 baseline for all feeds. The wind file ends in Feb 2026.

**Data and credit.** Every input is US-government public data or public-domain coastlines; citations, takedown route and the dedication are in `DATA-ATTRIBUTION.md` beside the study. Nothing here is a forecast or a NOAA product.

**Lessons folded into the Loom** (x3d.loom `LEARNINGS-obrian.md`, failure modes 576 to 582): run the semantic pass on generated scenes (the XSD passed three real defects), keep the XSD and viewer verdicts side by side when they disagree, a record claim names its measure, a read-back witness uses the builder's mask, fetch OPeNDAP one request per process.
