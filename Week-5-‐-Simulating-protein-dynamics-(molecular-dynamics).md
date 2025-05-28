### Main Paper: 
* [Shaw (2010) - _Atomic-Level Characterization of the Structural Dynamics of Proteins_](https://github.com/user-attachments/files/19670298/Shaw_2010_simulatingProteinFolding.pdf)

## Summary:

This paper discusses D. E. Shaw et al's long-timescale molecular dynamics simulation efforts. The previous state of the art of MD sims uses timescales on the order of microseconds, but Shaw's group uses a specialised supercomputer called Anton to perform 1-millisecond simulations of BPTI bovine protein. The long simulation timeframe permits measurement of feature lifetime (e.g., how long a specific hairpin geometry lasts). It also allows for measurement of motions on different timescales. For example, movement between energy wells on the potential energy landscape plot is on the order of 10 microseconds, whereas motions within the well "occur on a time scale that is faster by several orders of magnitude".

This paper seems to back the Anfinsen school of thought, where proteins approach a global minimum potential energy by passing through conformational metastable states. The simulations all approach the same final native state over repeated iteration and over differing initial conditions, suggesting that the proteins are reaching the same "bottom" well.

## Figures:
### Figure 1
The x-ray crystallography  structures are overlaid against the resulting molecular dynamics structures, revealing impressive agreement for villin and FiP35 proteins. This evidence supports the viability of using molecular dynamics to arrive at a folded structure for proteins that previous computational attempts at predicting had struggled to do. Although the evidence for these proteins is fairly solid, the authors mention in the body of the paper that the choice of force field may lead to "nonphysical" simulation under certain scenarios, and so this successful attempt may not be universal for all proteins.

While comparison to the crystal structure is useful as a reference for the native conformation, it has limitations. X-ray crystallography provides only a static snapshot. Proteins are dynamic molecules that can adopt multiple conformations in solution, so it is also important to examine whether the simulated structure exhibits similar flexibility. It is also important to note that arriving at the "correct" simulated structure does not give us any information about the steps taken to arrive at that structure.

### Table 1

In table 1, the calculation for the contact approximation is phi = (N_i^TSE - N_i^U)/(N_i^F - N_i^U), where N_i is the fraction of side-chain contacts for residue i. In this case, N_i^TSE represents the fraction during transition state and N_i^F represents the folded state. A phi value of ~1 means that the protein contains all of the same interactions and local environments in both the TSE and folded states, as the phi calculation equals 1 when N_i^TSE = N_i^F. As N_i^TSE becomes more close to the unfolded state, N_i^U, phi becomes ~0. This is starkly different from the reaction rate method  (labeled as MD or Molecular Dynamics in the table, which is misleading because all values are obtained from molecular dynamics) as the reaction rate method requires calculating the ratio of energy barriers/changes in a mutated species versus the wild type of the protein of interest.

As the MD and contact approximations for phi are pretty similar, the paper justifies the use of contact approximations in inferring the structural properties of the TSE, as this is much less computationally intensive as it doesn't require rigorous "checking" of energies throughout a given simulation to obtain accurate energy barriers for both wild-type and mutated proteins. The contact approximation only requires two extra calculations within a given molecular dynamics simulation, making it a cheap and useful qualitative approximation, as shown in table 1.

### Figure 2
Part A in figure 2 shows 2 different trials of observing how close to the native state FiP is over 100 microseconds. Over the 2 trials, there are 8 folding transitions and 7 unfolding transitions observed. The experiments are conducted at melting temperature to make the transitions more frequent. The FiP is in a folded state for 60% of the time.

Part B shows the order in which the tip of hairpin 1, the entirety of hairpin 1, hairpin 2, and the whole protein fold and unfold. When folding, the order is tip of hairpin 1, the rest of hairpin 1, hairpin 2, and the rest of the protein. The protein unfolds in the same order, suggesting that the protein folds and unfolds along the same singular path.

Part C shows the simulated "Transitional State Ensemble". From the structures, we can see that one pin (the blue parts) has already been formed in the Transitional State. 

This "Transitional State Ensemble" is an ensemble of structures that are equally likely to fold or unfold. This ensemble exists because the simulation is performed at the "melting temperature", where the proteins will equally likely to fold or unfold. Part D further confirmed this. In Part D, 4 simulations are conducted on 101 structures from the Transitional State Ensemble, and Pfold is the frequency that the proteins do fold within the 4 simulations. We see that the red line closely resembles a binomial distribution centered at 0.5, confirming that each structure is equally likely to fold as it is to unfold.

In Part E, A phi value of ~1 suggests that the interactions formed by a residue in the native state are also present in the TSE, whereas a value close to zero indicates that the native-state interactions are not present in the TSE. In this graph, we can see that the residues corresponding to the first hairpin have phi values close to 1, also indicating that they are almost formed in the TSE. 

### Figure 3

### Figure 4
Part A in figure 4 shows a 1 ms simulation of BPTI. Here the y axis represents Backbone RMSD to the Native protein and the x-axis gives the simulated time in ms. Backbone RMSD to native protein measures the Root Mean Square Deviation of the predicted protein to the Native protein. What this actually measures is this: sqrt((X_predicted - X_native)^2 + (Y_predicted - Y_native)^2 + (Z_predicted - Z_native)^2). We can see that when this value is higher, the protein is in an unfolded state and when the value is lower the protein is in a folded state. Figure 8 shows 5 distinct stable configurations of the protein, each of these may represent a different protein configuration. We don't exactly know which state is the most stable as every measurement is respective to the crystal structure. 

Part B in Figure 4 depicts average dynamical content vs time. Here we can see that side chains have much more movement than the backbone. This may lead us to beleive that most interactions are betweeen side chains, rather than backbone movement. 

Part C in figure 4 shows the crystal structure of BPTI, and highglights aromatics that rotate slowly in purple and those that rotate quickly in orange. There does not seem to be any distinction between the two, and it does not seem to be predictable. 

Part D in figure 4 shows survival probability of water vs time. This is significant because alpha helix structures will shoot out water when final forming their correct shape. Therefore this graph, in a way, shows the amount of time for this nucleation site to form, which then catalyzes the formation of the rest of the protein. 