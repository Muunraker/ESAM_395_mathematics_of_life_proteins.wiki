### Main Paper: 
* [Shaw (2010) - _Atomic-Level Characterization of the Structural Dynamics of Proteins_](https://github.com/user-attachments/files/19670298/Shaw_2010_simulatingProteinFolding.pdf)

## Summary:

This paper discusses D. E. Shaw et al's long-timescale molecular dynamics simulation efforts. The previous state of the art of MD sims uses timescales on the order of microseconds, but Shaw's group uses a specialised supercomputer called Anton to perform 1-millisecond simulations of BPTI bovine protein. The long simulation timeframe permits measurement of feature lifetime (e.g., how long a specific hairpin geometry lasts). It also allows for measurement of motions on different timescales. For example, movement between energy wells on the potential energy landscape plot is on the order of 10 microseconds, whereas motions within the well "occur on a time scale that is faster by several orders of magnitude".

This paper seems to back the Anfinsen school of thought, where proteins approach a global minimum potential energy by passing through conformational metastable states. The simulations all approach the same final native state over repeated iteration and over differing initial conditions, suggesting that the proteins are reaching the same "bottom" well.

## Figures:
### Figure 1
The x-ray crystallography  structures are overlaid against the resulting molecular dynamics structures, revealing impressive agreement for villin and FiP35 proteins. This evidence supports the viability of using molecular dynamics to arrive at a folded structure for proteins that previous computational attempts at predicting had struggled to do. Although the evidence for these proteins is fairly solid, the authors mention in the body of the paper that the choice of force field may lead to "nonphysical" simulation under certain scenarios, and so this successful attempt may not be universal for all proteins.
### Table 1

The calculation for the contact approximation is phi = (N_i^TSE - N_i^U)/(N_i^F - N_i^U), where N_i is the fraction of side-chain contacts for residue i. A phi value of ~1 means that the residue is already folded in the TSE, as the phi calculation equals 1 when N_i^TSE = N_i^F. As N_i^TSE becomes more close to the unfolded state, N_i^U, phi becomes ~0.

As the MD and contact approximations for phi are pretty similar, the paper justifies the use of contact approximations in inferring the structural properties of the TSE, as this is much less computationally intensive as compared to the molecular dynamic simulations and measuring reaction speeds to determine the change in the change in energy.