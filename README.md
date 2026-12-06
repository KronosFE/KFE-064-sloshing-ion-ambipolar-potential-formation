# KFE-064: Sloshing-Ion Ambipolar-Potential Formation in a D–³He Tandem-Mirror Burner: The Density-Ratio–Potential Pareto and Non-Maxwellian Tail Control

- **Paper:** [10.5281/zenodo.24546875](https://doi.org/10.5281/zenodo.24546875)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The engineering gain of a D–³He tandem-mirror burner is set, through an exponential Pastukhov confinement law, by the ambipolar potential its high-field end plug can hold. This record formalises the plug as a coupled electrostatic-kinetic problem and settles its four load-bearing questions together, each a frozen anchor of the Kronos Physics De-Risking Register solved on a GPU high-performance-computing campaign. A reduced kinetic-orbit calculation confirms that a 50-degree sloshing load forms twin, off-midplane potential peaks at normalised axial position 0.24 with an ambipolar well depth 0.38 T_i between them, a confining structure rather than a non-confining midplane spike. Mapping the plug-to-central density ratio R from 8 to 24 resolves a Pareto knee at the canonical R = 16: the plug potential has already saturated to 248.7 keV (e phi_i/T_i 2.76, the Boltzmann target ln 16 = 2.773, at a synchrotron-pinned electron temperature 89.7 keV), while the engineering gain climbs a steep cliff beyond it (Q_E 1.318, 2.73, 23.5 over R 16, 20, 24), so the local logarithmic gain sensitivity is a modest 1.1 at the knee and diverges past R = 20. A WarpX one-dimensional hybrid study of the end cell shows the drift-cyclotron-loss-cone mode quenched monotonically by an energetic isotropic stabilizer, the normalised growth rate falling 0.037, 0.024, 0.011 and fully suppressed for a stabilizer fraction of 0.30 to 0.45. Finally, a one-dimensional Fokker-Planck treatment shows the plug distribution is strongly non-Maxwellian, so injection energy is a real control that enriches the fusion-relevant supra-thermal tail above 4 T_i and reshapes the charged-particle spectrum feeding direct conversion at eta 0.49. The plug's potential, its optimal operating ratio, its microstability control, and its distribution character are established together, on a plug field held distinct from the breeder centrepost. Public baseline only: no financial, supply-chain, or intellectual-property content.

## What is in this repository

| Path | Contents |
|---|---|
| [`sloshing-ion-ambipolar-potential-formation-in-a-d-3he-tandem.pdf`](sloshing-ion-ambipolar-potential-formation-in-a-d-3he-tandem.pdf) | The paper, print-clean PDF |
| [`sloshing-ion-ambipolar-potential-formation-in-a-d-3he-tandem.html`](sloshing-ion-ambipolar-potential-formation-in-a-d-3he-tandem.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-064%20%E2%80%94%20sloshing-ion-ambipolar-potential-formation-in-a-d-he-ta/sloshing-ion-ambipolar-potential-formation-in-a-d-3he-tandem.html)) |
| [`KFE-064_package/`](KFE-064_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-064_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-064_LICENSE-DATA`](KFE-064_package/KFE-064_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-064_package
sh KFE-064_verify.sh       # check every file against its SHA-256 checksum
sh KFE-064_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-064_REPRODUCE.md`](KFE-064_package/KFE-064_REPRODUCE.md).
Provenance and validation: [`KFE-064_PROVENANCE.md`](KFE-064_package/KFE-064_PROVENANCE.md).
Field definitions: [`KFE-064_DATA_DICTIONARY.md`](KFE-064_package/KFE-064_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Sloshing-Ion Ambipolar-Potential Formation in a D–³He Tandem-Mirror Burner: The Density-Ratio–Potential Pareto and Non-Maxwellian Tail Control*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546875

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
