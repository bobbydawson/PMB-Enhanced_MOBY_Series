# MOBY Reference Internal Dosimetry Data

Reference internal-dosimetry data for the MOBY whole-body computational phantom of the
laboratory mouse, accompanying:

> Carrasco-Rojas N E, Dawson R J, Choi C, Sforza A J, Shin B, Strecker N A, Carter L M,
> Beekman C, Segars W P, Kesner A L, Paganetti H, Bolch W E.
> *Enhancements and Reference Internal Dosimetry Data for the MOBY Whole-Body
> Computational Phantom of the Laboratory Mouse.* Physics in Medicine & Biology (2026).

Data are provided for **twelve phantoms**: both sexes (`M`, `F`) at six total-body masses
(**10, 15, 20, 25, 30, 35 g**, in 5-g increments). Throughout the filenames,
`MOBY_<sex>_<mass>` identifies a phantom — e.g. `MOBY_M_25` is the 25 g male phantom.

Region codes (the **Short Name** column of the region-mapping tables below, e.g. `Liver`,
`Ht-wall`, `R-marrow`) are the same codes used in the `Source` and `Target` columns of the
S-value and SAF files.

---

## S-value tables — `MOBY_<sex>_<mass>_S-values.txt.gz` (12 files)

Radionuclide *S*-values (absorbed dose to a target region per unit time-integrated
activity in a source region) in **mGy/MBq-s**, computed for **1252 radionuclides**
following the MIRD schema with ICRP-107 nuclear decay data.

Comma-separated, **no header row**. If a header were present it would read:

```
Element,Isotope,Phantom,Source,Target,Total,Photon,Electron,Beta,Alpha,AlphaRecoil
```

`Total` is the overall *S*-value; the final five columns are its decomposition into
photon, electron, beta, alpha, and alpha-recoil contributions (`Total` = their sum).
Each file holds one row per radionuclide × source-region × target-region combination
(1252 radionuclides × 3,496 region pairs = 4,376,992 rows). Numeric values are given to
**6 significant figures** in scientific notation; exact zeros are written as `0`.

Each file is **gzip-compressed** (`.txt.gz`, ~50 MB; ~361 MB uncompressed) to stay within
GitHub's 100 MB per-file limit. Decompress with `gunzip MOBY_M_25_S-values.txt.gz`, stream
with `gzcat`/`zcat`, or read directly in Python — e.g.
`pandas.read_csv("MOBY_M_25_S-values.txt.gz", header=None)`, which detects gzip
automatically.

## Specific absorbed fractions — `MOBY_<sex>_<mass>_<particle>_SAFs.csv` (36 files)

Specific absorbed fractions (SAF = absorbed fraction ÷ target mass) in **kg⁻¹**, one file
per phantom and radiation type (`photon`, `electron`, `alpha`). Wide-format matrix with a
header row:

```
Target,Source,<E1>,<E2>, … ,<En>
```

Each data row is one target–source region pair (~3,496 pairs); the remaining columns give
the SAF at each monoenergetic particle energy (in **MeV**). The photon and electron files
share an energy grid spanning 0–10 MeV; the alpha files use a grid spanning 0–12 MeV. The
first energy column (`0`) is the zero-energy limiting SAF: `1/m_T` for self-irradiation
(source = target) and `0` for non-contacting cross-fire pairs.

## Region-mapping tables — `Source_surrogates_<sex>.csv`, `Target_surrogates_<sex>.csv` (4 files)

Mapping between MIRDcalc reference regions and the MOBY phantom organs used to represent
them (sex-specific: male includes Prostate; female includes Ovaries, Uterus, Breast).

- **`Source_surrogates_<sex>.csv`** — columns
  `MIRDcalc Source Region, Short Name, MOBY Surrogate(s)`. Where a region is represented by
  more than one MOBY organ, the per-organ mass fractions are given in parentheses.
- **`Target_surrogates_<sex>.csv`** — columns
  `MIRDcalc Target Region, Short Name, MOBY Surrogate(s), Combine Mode, Mass Scale Factor, Notes`,
  documenting how each target is mapped, combined, and mass-scaled.

## Target organ masses — `Target_masses.csv` (1 file)

Target-region masses (in **kg**) for all twelve phantoms. Columns:
`MIRDcalc_Target, MOBY_F_10, … , MOBY_M_35`, one row per target region.

## Phantom reference annexes — `ANNEX A.pdf`, `ANNEX B.pdf`

- **`ANNEX A.pdf`** — organ identification number, medium, density (g cm⁻³), and mass (mg)
  of every organ/tissue in the unscaled male and female MOBY tetrahedral-mesh phantoms.
- **`ANNEX B.pdf`** — list of media and their elemental compositions (percentage by mass)
  and densities (g cm⁻³) for the MOBY mesh-type reference phantom.
