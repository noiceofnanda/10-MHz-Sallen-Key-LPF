# 10-MHz Sallen-Key Low-Pass Filter

A second-order Sallen-Key low-pass filter using a CMOS operational amplifier, designed and simulated in Cadence Virtuoso with a TSMC 65 nm process.

## Contents

- `cadence/libraries/Sallen-Key-LPF/` — original OA library containing the LPF schematic and related op-amp/support cells.
- `cadence/source-variants/Sallen-Key-LPF/` — alternate `OP_amp` and `op_amp` Cadence cell folders preserved separately; the LPF schematic references `OP_AMP`, which is retained in the active library.
- `cadence/cds.lib` — local library map; launch Virtuoso from the `cadence` directory and pass this file as the library definition.
- `docs/report/LPF.pdf` and `LPF.tex` — compiled report and LaTeX source, including the original figures and Monte Carlo result images.
- `data/ramp` — supplemental analysis data from the Cadence workspace.

The Sallen-Key library was a combined coursework library that also contained cells for other coursework designs. The active copy uses the newest archived version of each repeated file and retains `OP_AMP`, which the LPF schematic references. The alternate `OP_amp` and `op_amp` cell folders are preserved under `cadence/source-variants/Sallen-Key-LPF/` because Windows cannot store all three case-only variants in one library. The folder name is descriptive; the Cadence library identifier in `cds.lib` is retained so the native OA references remain intact. The original ZIP remains unchanged.

## Opening and requirements

Set `TSMCN65_LIB` to your local tsmcN65 library directory. Check the installation paths in `cadence/cds.lib` and the model paths in the saved ADE states before simulation.

Use Cadence Virtuoso/Spectre with the matching TSMC 65 nm PDK. From the `cadence/` folder, start Virtuoso with `cds.lib` (for example, `virtuoso -cdslib cds.lib`). Confirm that `tsmcN65`, `basic`, and `analogLib` resolve to your installation. The proprietary PDK, Cadence software, and model files are not bundled.

Simulation and PVT/Monte Carlo results are included as submitted; they were not independently rerun during organization.