### Main Paper: 
* [Marks et al. (2011)](https://github.com/user-attachments/files/19542232/Marks_etal_2011-3d-structure-from-evolutionary-seq-variation.pdf) - Protein 3D Structure Computed from Evolutionary Sequence Variation

## Summary:
This paper applies the direct coupling analysis approach to tackle the problem of understanding protein structure. The process uses a distribution that follows the structure of an Ising spin model to capture the probability. 

## Figures:

### Figure 1
Fig 1 demonstrates inferring structure from a pair of coupled mutations. The left image shows several sequences in a multiple sequence alignment and indicates a pair of positions that are correlated. When the amino acid at one of these positions change, the amino acid at the other position also changes. If such a pair is identified, then one could infer that those two positions are close to each other in the folded state (right). The arrow going from left to right is larger because we can infer that a coupled pair are physically close, but we can not infer that a physically close pair is necessarily coupled.

In the depiction on the left side of Figure 1, each row represents an individual protein sequence from an evolutionarily related family of proteins.  The columns align these sequences, so each column corresponds to a specific amino acid position within the protein family.  This alignment allows for the identification of positions that have co-evolved, as indicated by the correlated mutations.

### Figure 2

### Figure 3
Mutual information (MI) is a local measure that looks at how often two positions in a protein alignment vary together compared to how often you’d expect them to vary if they were independent, it basically compares the observed joint frequency of amino acids at positions i and j with the product of their individual frequencies . Direct information, by contrast, comes from fitting a global “maximum entropy” model to the entire alignment so that it teases apart true pairwise couplings from indirect, transitive effects (like AC correlations caused by both A and C coupling to B). In practice DI outperforms MI because it greatly reduces false positives and spreads its top scoring contacts more evenly along the sequence (rather than clustering them in a few hot spots, as MI tends to do). You don’t see predicted contacts right on the diagonal because those would be trivial self neighbor effects (positions next to each other in sequence, which are usually ignored), so both MI and DI focus on more informative, non‐local pairings.


### Figure 4
Fig. 4A details "Top Ranked" predictions and "Best TM-score predictions" with C$\alpha$ rmsd error to the crystal structure as an indicator of accuracy. "Top-ranked" is a measurement in which higher rankings are more geometrically feasible to occur in our everyday world. "Best TM-score predictions" is based upon the percentage of residues of the predicted structure that are within a threshold proximity of the actual crystal structure residues. For both of these rankings, there is important notation to understand. On the sidebar $\alpha$ corresponds to alpha helix containing, $\beta$ corresponds to beta helix containing, and 7tm $\alpha$ corresponds to containing 7 transmembrane helicies. There is also the notation of (#1,#2) where #1 corresponds to the size of the protein domain and #2 corresponds to the number of residues. 

Fig 4B shows the process of choosing a representative protein for a specific type of protein that is being tested in the process outlined in the paper. Three proteins are detailed here: ELAV4_HUMAN (small protein), RASH_HUMAN (medium protein), and TRY2_RAT (large protein). In each case, each dot represents one iteration through the process outlined in the paper (MSA -> Distance constraints -> annealing -> MD). By the end of this process, proteins trying to represent the same protein can have many differences. This is shown by the vast distribution of dots in the graphs. The dot with the lowest gmsd error and highest ranking score is presumably chosen to be the representative protein in Fig 4A. 

One hypothesis for the vast distribution among the dots is that during the annealing process the proteins could have fallen into different energy wells. Another is that these differences are due to the fact that we are testing all of the proteins against just one of the homologous protein types - this could lead to a bias. 

### Figure 5
These three figures (for three different proteins) are visual representations of the accuracy of the top-ranked prediction simulation discussed in this paper. The gray represents contacts between positions of the protein's crystallized structure, as seen via experimentation. 

The red represents the DI (direct information) constraints from statistical analysis, that are inputs of the simulation. The blue represents contacts as predicted by the simulation. We can see that the blue appears to be relatively accurate, as it overlaps much of the gray. It is also important to note that the simulation can make accurate contact predictions in locations where a DI constraint was not input. Additionally, the simulation can accurately predict no-contact positions where an incorrect DI constraint was input, highlighted by the circles. It is important to note that there are some cases where there are false positives which is noted in the caption. This would occur when there is blue and there isn't any gray overlap.

Ras and Elav4 seemed to have slightly better results with there not being any areas that don't have blue or grey overlap. In trypsin, there is an area with gray which shows the experimental data and it doesn't have any blue. This may suggest that some proteins are harder to predict than others. There could also be some other explanation. 
 
Figure 5 is different from figure 3. While both figures include DI constraints predicted from statistical analysis, as well as the experimental contacts of the crystalized proteins, the last piece of information is different. Figure 3 includes MI (mutual information) contacts, while figure 5 includes simulation predicted contacts. Figure 3 is more to the difference between the mutual information and direct information methods, not analyzing the actual predictions. Finally, figure 3 does not include the protein Trypsin, which is included in figure 5.

### Figure 6

Figure 6 in Marks _et al_.'s study evaluates various statistical models for predicting residue-residue contacts in proteins. The results highlight that global models, such as BNM and DI, consistently outperform local models (MI and SCA) in terms of true positive rates. The global models successfully reconstruct 3D structures that align with observed crystal structures. The proportion of true positives is determined by ranking predicted residue pairs based on their statistical association and comparing them to experimentally solved crystal structures. A positively predicted contact is classified as true if the residue pairs fall within a specific atomic distance threshold. For a given number of constraints (or predicted contacts used) the proportion can then be easily calculated.

The trends in Figure 6A are not strictly monotonic because lower-ranked constraints introduce false positives, which in turn disrupt prediction accuracy. Initially, adding constraints improves true positive rates, but as spurious correlations accumulate, fluctuations arise, particularly for local models that lack mechanisms to filter out indirect correlations. Additionally, if the system is constrained to too few interactions, especially for larger protein chains, many of the "real" interactions are not used to describe the system. This can be best observed in 6A for RASH_HUMAN where an increase in the proportion of true positives can be seen, indicating that more constraints successfully describe the system, even if they aren't the highest ranked.

The study also contrasts SCA and DCA models, showing that SCA (which assesses residue covariation independently) performs worse than global approaches like DCA and DI. Since DCA ensures statistical consistency across all residue pairs, it produces more reliable contact maps and ultimately leads to more accurate 3D structural predictions.

As seen from Figure 6A, the BNM method sometimes has accuracy close to the DI methods.Therefore the authors also produced structures of proteins with BNM. During this process, all the MD simulation is the same. The only difference is that BNM is used to predict residue contact instead of DI.
