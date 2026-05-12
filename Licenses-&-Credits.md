_Owner: OSU Visualization Team | Last updated: 2026-04-24 | Status: Draft_

# Licenses & Credits

## Purpose
Third-party dependencies, licenses, and attributions for material redistributed
with the LBNL low-energy beta particle visualization tool.

The canonical user-facing summary of redistributed-code obligations lives at
repository root in [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md); this
wiki page is the deeper project-maintainer reference.

## Third-party runtime dependencies

| Package | License | Redistribution notes |
|---------|---------|----------------------|
| astropy | BSD-3-Clause | No extra notice required |
| h5py | BSD-3-Clause | No extra notice required |
| mlccd-diffusion | (internal, LBNL) | Private repo; verify licence with LBNL before any external redistribution |
| mlccd-models | (internal, LBNL) | Private repo; verify licence with LBNL before any external redistribution |
| mysql-connector-python | GPL-2.0 with FOSS exception | Dynamic linking only — FOSS exception applies to our use |
| numpy | BSD-3-Clause | No extra notice required |
| opencv-python | Apache-2.0 | NOTICE text included on distribution if redistributing binaries |
| pyqtgraph | MIT | Notice included on distribution |
| PySide6 | LGPL-3.0 | Ship as-is; do not statically link; relink rights preserved |
| python-dotenv | BSD-3-Clause | No extra notice required |
| PyYAML | MIT | Notice included on distribution |
| pyzmq | BSD-3-Clause | No extra notice required |
| scikit-image | BSD-3-Clause | No extra notice required |
| scipy | BSD-3-Clause | No extra notice required |
| superqt | MIT | Notice included on distribution |
| watchdog | Apache-2.0 | NOTICE text included on distribution |
| Pillow (packaging-only) | MIT-CMU / HPND | Notice included on packaged distribution |
| PyInstaller (packaging-only) | GPL with bootloader exception | Bootloader exception covers bundled apps |

## Third-party bundled assets

### DejaVu Fonts

- **What:** `DejaVuSans.ttf`, `DejaVuSansMono.ttf`
- **Used by:** `DirectPNGClusterExportService` for axis ticks, axis labels,
  title, and metadata panel text in exported cluster card PNGs.
- **License:** Bitstream Vera Fonts Copyright (permissive, MIT-style)
  — reproduction and distribution permitted with the full license text.
- **License text location in source:** `src/le_beta_vis/common/fonts/LICENSE_DEJAVU`
- **License text location in packaged bundles:** `le_beta_vis/common/fonts/LICENSE_DEJAVU`
  (shipped via `pyproject.toml` package-data and `packaging/lbnlvis.spec` datas).
- **Upstream:** [https://dejavu-fonts.github.io/](https://dejavu-fonts.github.io/)

Copy of the license travels with every wheel and PyInstaller bundle so
redistribution obligations are met automatically.

### Material Symbols (Google)

- **What:** `delete.svg`, `grabber.svg`, `toggle_on.svg`, `toggle_off.svg`
- **Used by:** The Interactive Filter Stack UI in the Raw Data View's Vis tab
  — grabber icon on filter cards (drag handle), trash icon on the delete
  button, and the pair of icons used by the custom `_IconToggle` widget that
  renders each card's enabled state.
- **License:** Apache License, Version 2.0.
- **License text location in source:**
  `src/le_beta_vis/resources/icons/LICENSE_MATERIAL_SYMBOLS`
- **License text location in packaged bundles:**
  `resources/icons/LICENSE_MATERIAL_SYMBOLS` (shipped via the wholesale
  `(str(RESOURCES), "resources")` tuple in `packaging/lbnlvis.spec`, so no
  per-asset entry is required).
- **Upstream:** [https://fonts.google.com/icons](https://fonts.google.com/icons)
- **Modifications:** Renamed only (project-local naming convention). The
  upstream fill colour `#e3e3e3` is substituted at render time by
  `frontend.icons.load_icon(name, color=...)`; the source SVG bytes ship
  unchanged. See [Front-Design-Interactive-Filter-Stack](Front-Design-Interactive-Filter-Stack) for the runtime recolouring pattern.

Copy of the license travels with every wheel and PyInstaller bundle for the
same reason as the DejaVu fonts entry above.

## Credits / attributions

### Project origin
- **Dr. Emil Rofors** (LBNL) — primary author of the paper that inspired the
  project; ongoing technical reviewer.
- **Dr. Ryan Heller** (LBNL) — co-author; consulted on physics conversions
  and classification model behaviour.

### Development
- **OSU Visualization Team (Capstone 2025–2026)** — Juan V. Guerrero, Troy
  (backend), with William Pfeil as instructor advisor. Nicholas contributed 
  during Fall and Winter terms.

### Third-party inspirations
- DejaVu fonts are bundled because matplotlib ships them in the same spot —
  we lifted the TTFs and license together to keep rendering parity while
  removing matplotlib from the critical path.
- OpenCV's built-in colormap family (`VIRIDIS`, `PLASMA`, `INFERNO`, `MAGMA`,
  `JET`, `BONE`, `HOT`, `COOL`) underpins `common.ColormapLUT`; our GRAYSCALE
  path is a plain numpy ramp because OpenCV does not ship one.

## Maintenance

When adding a new runtime dependency:

1. Add the entry to the "Third-party runtime dependencies" table above.
2. If the package requires a NOTICE-text redistribution (Apache-2.0, MPL,
   etc.), add the full notice to `THIRD_PARTY_NOTICES.md` at repo root.
3. If the package ships binary assets that we bundle (fonts, icons, data
   files), follow the DejaVu pattern: place the license next to the asset
   (`LICENSE_<NAME>`), add the glob to `pyproject.toml` package-data, and
   add the datas tuple to `packaging/lbnlvis.spec`.
