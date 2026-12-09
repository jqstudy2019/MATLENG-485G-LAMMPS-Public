# MATLENG 485G – LAMMPS Coursework & Term Project

Molecular dynamics coursework for **MATLENG 485G (UW–Milwaukee, Fall 2022)**, by John Quinn.
It contains five lab reports and a term project: **a tensile study of carbon nanomaterials (graphene, SWCNT and DWCNT) that compares seven interatomic potentials**, all run in [LAMMPS](https://docs.lammps.org/).

## Repository layout

```
labs/                         Lab reports (PDF)
  Lab1  Edge dislocation dissociation
  Lab2  Ni nanoparticle sintering
  Lab3  Au nanowire yield
  Lab4  CNT tensile test
  Lab5  SiC vapor deposition
project/
  Tensile_Template.lmp        Base tensile-test input script the project runs were built from
  potentials/                 Modified AIREBO / AIREBO-M potential files (see below)
  final-runs/                 Final tensile runs used in the report
    Graphene/  SWCNT/  DWCNT/   one folder per potential, plus an aggregate .xlsx of stress-strain curves
  swcnt-potential-comparison/ Earlier SWCNT runs (V22–V28) for the first pass of the potential comparison
report/
  Project-Proposal.pdf
  Final-Report.pdf            Full write-up, results and discussion
```

Each run folder holds:

| File | Contents |
|------|----------|
| `*.lmp` | LAMMPS input script |
| `*.lmpdat` / `*.data` | Atomic geometry (built with VMD + TopoTools) |
| `log.lammps` | LAMMPS log from the run |
| `out.*-Minimization-*.csv` | Stress after energy minimization |
| `out.*-Stress-Relax-*.csv` | Stress during equilibration at 300 K |
| `out.*-Tensile-Stress-*.csv` | Time-averaged stress (GPa) vs. strain during the pull |

Output filenames come from each script's `Sim_Name` variable, which wasn't always updated when a script was copied to a new potential. As a result:
- every DWCNT run writes `out.DWCNT_Tensile_V6_Airebo-*`, whatever the potential;
- `V22-airebo-orig` writes `V21` outputs, `V26-Tersoff` writes `V25` outputs, and `V28-LCBOP` writes `V27` outputs.

The folder name, and the `pair_style` in the script and `log.lammps`, tell you which potential was actually used.

# MATLENG 485G -  Term Project
## Potentials compared

| Folder name | `pair_style` | Potential file |
|-------------|--------------|----------------|
| Airebo (`Airebo-Real` for graphene) | `airebo` | `CH.airebo` |
| Modified Airebo | `airebo` | `mod.CH.airebo` |
| Airebo Morse | `airebo/morse` | `CH.airebo-m` |
| Modified Airebo Morse | `airebo/morse` | `mod.CH.airebo-m` (see note) |
| Tersoff | `tersoff` | `SiC.tersoff` |
| EDIP | `edip` | `SiC.edip` |
| LCBOP | `lcbop` | `C.lcbop` |

The stock files (`CH.airebo`, `CH.airebo-m`, `SiC.tersoff`, `SiC.edip`, `C.lcbop`) ship with LAMMPS in its `potentials/` directory and are not included in this repo.

**Modified potentials.** Both files in `project/potentials/` change only `rcmin_CC` from 1.7 Å to 2.0 Å, which moves the inner C–C cutoff of the REBO switching function outward. Every other parameter is the LAMMPS-distributed value.

- `mod.CH.airebo` is the modified AIREBO file.
- `modified-CH.airebo-m` is the modified AIREBO-M file.

> **Note on the "Modified Airebo Morse" final runs:** the `mod.CH.airebo-m` file those runs loaded was byte-identical to the stock `CH.airebo-m`. The results in `final-runs/*/Modified Airebo Morse/` are therefore effectively a repeat of stock AIREBO-M. The only run that used the genuinely modified AIREBO-M file is `swcnt-potential-comparison/V25-airebo-morse-modified/`, which loads `modified-CH.airebo-m`.

## Simulation setup (summary)

- `units metal`, `atom_style full`, non-periodic boundaries, `OMP` package
- Energy minimization (for DWCNT: the inner tube first, then both tubes)
- Equilibration at 300 K: `fix nve` with a CSVR thermostat on the body atoms, grips held fixed (50,000 steps, dt = 1 fs)
- Tensile pull: the end atoms are grouped as grips and pulled apart at 0.01 Å/ps for 400,000 steps
- Stress is the summed per-atom stress over the body atoms, divided by the body volume. Graphene and the CNT walls use a thickness of 3.34 Å.

See `report/Final-Report.pdf` for the full methodology, the stress-strain curves and the comparison with the literature.

## Running a simulation

1. Install LAMMPS with the `MANYBODY` package (for AIREBO, Tersoff, EDIP and LCBOP) and the `OPENMP` package.
2. Copy the required potential file into the run folder. Scripts load it by bare filename.
3. From inside the run folder:
   ```bash
   lmp -in DWCNT_Tensile_V6.lmp
   ```

Known quirk: `final-runs/DWCNT/Modified Airebo/DWCNT_Tensile_V6.lmp` asks for `mod-CH.airebo` (dash), while the file in this repo is named `mod.CH.airebo`. Rename one of them to match before you rerun it.

## License

MIT (see [LICENSE](LICENSE)). The exception is the files in `project/potentials/`, which are modified LAMMPS files and stay under GPL-2.0.

## Acknowledgements

The tensile input scripts were adapted from a template by Phani Ravi Teja Nunna, written for MATLENG 485G at UWM. The potential files are from the LAMMPS distribution, and their original contributors and citations are kept in each file's header.
