# PN Results for eccentric-equatorial orbits in Kerr spacetime

This repository contains the most up to date PN series expansions for eccentric-equatorial orbits in Kerr spacetime. Many authors have contributed to our knowledge of these series over the years. Below is a non-exhaustive list of results. Please add any peer reviewed results that are missing. Note that PN order given is the highest order to which all the terms are known. 

## Point particle results

## Fluxes 

## Energy Flux at Infinity
| PN order 	         | Authors                                                     | Reference                                                                                          |
|--------------------|-------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| 10PN-e^20          | J. Castillo, C. Munna, Z. Nasipak, J. D. Brown, C. R. Evans | [arXiv:2611.30437](https://arxiv.org/abs/2611.30437)

## Angular Momentum Flux at Infinity
| PN order 	         | Authors                                                     | Reference                                                                                          |
|--------------------|-------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| 10PN-e^20          | J. Castillo, C. Munna, Z. Nasipak, J. D. Brown, C. R. Evans | [arXiv:2611.30437](https://arxiv.org/abs/2611.30437)

## Data release and tutorial

The flux series agree with version 1.1 of the data release at [UNC-Gravitational-Physics/EMRIs-Kerr-Eccentric-Equatorial-Null-Infinity-Fluxes](https://github.com/UNC-Gravitational-Physics/EMRIs-Kerr-Eccentric-Equatorial-Null-Infinity-Fluxes), which also has a tutorial notebook in Mathematica.

## Using the flux series

The flux series contain the functions `RePsi`, `ImPsi`, and `RePsiT`, and the symbol `kapM1`. They are defined under `"ExtraFunctions"` in each file and are not applied automatically. The symbol `Logp` stands for `Log[p]`. To evaluate a series, apply the definitions first:

```mathematica
<< PostNewtonianSelfForce`
data = PostNewtonianExpansion["Kerr/Eccentric/Flux/Energy/Infinity"];
series = Normal[data["Series"]] /. data["ExtraFunctions"] /. Logp -> Log[p];
```

## Redshift
| PN order 	         | Authors                                              | Reference                                                                                          |
|--------------------|------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| 8PN-e^10, 6PN-e^16 | C. Munna                                             | Phys. Rev. D 108:084012 (2023), [arXiv:2307.11158](https://arxiv.org/abs/2307.11158)               |
