# LiFePO4–graphite battery: VASP calculation data

This archive contains the input files and selected raw VASP outputs for 20 completed calculations used in a 2026 course presentation on first-principles modeling of battery materials. It is a curated dataset, **not** a complete record of every trial calculation or a full Li–Fe–P–O phase diagram.

## Contents

| Directory | Calculations | Purpose |
| --- | --- | --- |
| `01_endpoint_relaxation/` | LiFePO4, FePO4, bcc Li | Relaxed structures and endpoint energies for the cathode voltage. |
| `02_endpoint_static/` | LiFePO4, FePO4, bcc Li | Static energies and electronic-structure data on the relaxed structures. |
| `03_half_lithiation/` | Three Li-vacancy arrangements × two magnetic seeds | Static calculations for candidate homogeneous Li0.5FePO4 configurations. `Li12`, `Li13`, and `Li14` identify the two occupied Li sites among the four sites in the parent cell. |
| `04_graphite_relaxation/` | AB graphite, LiC6, LiC12, bcc Li | Relaxed structures for the graphite-electrode comparison. |
| `05_graphite_static/` | The same four materials | Static energy and electronic-structure data for that comparison. |

Each case contains its own `INCAR`, `KPOINTS`, and `POSCAR`. Depending on the calculation, selected outputs include `OUTCAR`, `OSZICAR`, `CONTCAR`, `XDATCAR`, `DOSCAR`, `EIGENVAL`, and `IBZKPT`. `vasprun.xml` is stored losslessly as `vasprun.xml.gz` to keep individual files below GitHub's size limit; it can be read by software that supports gzip or decompressed with `gzip -dc vasprun.xml.gz > vasprun.xml`.

The phosphate calculations use spin-polarized PBE+U with a 4.3 eV effective U on Fe 3d; the graphite calculations use PBE with the D3(BJ) dispersion correction. VASP 5.4.4 was used. The exact settings, k-point meshes, magnetic seeds, and convergence criteria are recorded in each case's `INCAR`, `KPOINTS`, and `OUTCAR`. Energies from cells of different sizes must be normalized before comparison.

## POTCAR and reproducibility

`POTCAR` is **not included in this public archive** because VASP pseudopotentials are restricted to authorized users. The required PAW datasets, in the order used by each `POSCAR`, can be identified from the `TITEL` entries in the corresponding `OUTCAR`:

| Species | PAW dataset |
| --- | --- |
| Li | `PAW_PBE Li_sv 10Sep2004` |
| Fe | `PAW_PBE Fe_pv 02Aug2007` |
| P | `PAW_PBE P 06Sep2000` |
| O | `PAW_PBE O 08Apr2002` |
| C | `PAW_PBE C 08Apr2002` |

For verification against the original combined `POTCAR` files, their SHA-256 checksums are:

| Composition/order | SHA-256 |
| --- | --- |
| Li–Fe–P–O | `cf15d7b686635c1fcb65d8b4e24ae1d3d7642afb8f55e1827acfed4439f56eaa` |
| Fe–P–O | `3a1b079962ec5a1eed31420d08dbb3fb271c4fc6e3a2bb489dc3a55dddf081b3` |
| Li | `201875120238865c2f235e24081bce20639c4ae21bc4e97e31f9e3b7cc8fb95b` |
| C | `e324f39f282d3fd6b99a7bff390f4b2441edd3dd3eac607d1f1c01376f3d0dc0` |
| Li–C | `299e5b9e0660253863ccb853d39c52216b5aae6bd9f84145519192a41a705173` |

The VASP forum [explains which POTCAR identifiers may be shared publicly](https://www.vasp.at/forum/viewtopic.php?t=19555). A separate local-only copy of this archive retains the original `POTCAR` files.

## Scope and limitations

Only completed calculations that support the presentation are included. Failed or unfinished surface calculations, migration-path trials, convergence sweeps, scheduler logs, plotting scripts, figures, `WAVECAR`, and `CHGCAR` are excluded. The half-lithiated cases sample a small set of configurations and do not by themselves establish the complete 0 K convex hull or a finite-temperature phase diagram.
