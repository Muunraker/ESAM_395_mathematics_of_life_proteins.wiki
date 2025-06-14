### Main Paper: 
* [Ranganathan et al. (1999)](https://github.com/user-attachments/files/19542211/Ranganathan_etal_1999-statistical-couplings-analysis.pdf) - Evolutionarily Conserved Pathways of Energetic Connectivity in Protein Families

## Summary:

## Figures:

### Figure 1
Figure A is the overall distribution of all 20 types of amino acids across all proteins in PDB. It compares the general Swiss-Prot protein database (in black bars) and the PDZ proteins (gray bars). The distributions look to be pretty similar. This is analogous to both databases using the same letters and roughly the same amount of times 

Figure B and C are the distributions of the 20 types of amino acids at position 76 and 99 across PDZ family. In figure B, we see a huge difference in the amino acid represented by H. This is further exacerbated when it is noticed that the scale has larger increments. This basically means that in the PDZ database, at position 76, H is way more likely to be found than in the other database. This is like always finding a specific letter in the third letter of a word. We don't see this same trend (or at least not to the same amount) in figure C which represents position 99.

Figure D shows "how different" the distribution of amino acids at each position in the PDZ family is from the overall distribution across the entire PDB database. This may show the areas of most activity and maybe ties to the functional part of the protein. This is important because it shows which part of the protein is the most important. 

Figure E and F express one of the main themes of this paper. They show that the positions where the distribution of amino acids is very different from the overall distribution (these positions are colored in red) across the entire PDB are very likely to be the "functional site" of the protein. This could correlate with position 76. It is important to note this is not necessarily the middle of the protein and there isn't a clear pattern. There can also be multiple functional sites not close to each other. This further complicates the protein problem but is important to understand.



### Figure 2
Figure 2 shows how a perturbation of the natural distribution of amino acids at given positions of a protein structure can modify the distribution of amino acids at other positions.
Figure 2a compares the standard distributions of amino acids for positions 63 and 34 in the PDZ domain family. In the graphs, black bars represent the standard distributions at those locations, while the gray bars represent the distribution after the perturbation takes effect. In the top right, a measure of $\Delta$ $\Delta$ G stat is shown. This value represents a theoretical "energy" difference between the distributions based on the units of energy levels in the Boltzmann distribution. These locations were specifically chosen to showcase a position with very restricted choice in amino acids and one with high variation, while still being closely coupled to position 76.
Figure 2b shows this $\Delta$ $\Delta$ G stat for each of the positions in the chain given the same perturbation. The perturbation in this case is selecting only the strands that have histidine at location 76. This "deviance" from the standard PDZ domain family is measured to be 6.45 in the $\Delta$ $\Delta$ G stat measurement system.
Figures 2c through 2f show a 3D representation of the PDZ domain structure where the color from blue to red shows the measure of $\Delta$ $\Delta$ G stat at that given location. These figures show which sites might be considered "active sites", as position 76 is the binding site for these proteins. This means that when perturbed, the biggest changes would be found in the sites that are coupled to the binding site. This then implies that they too are important to function.

### Figure 3

Part A shows how coupled several positions are with respect to position 76. The leftmost group contains positions that are both coupled and are physically close to 76 in the 3D shape, the middle group contains positions that are coupled with 76 but are not physically close, and the rightmost group contains positions that are not couple with 76. The y-axis is the measure of how coupled the two positions are as quantified by the papers formula for delta delta G_stat.

Mutant cycle analysis is an experimental technique employed in this study to quantify the energetic interaction between two mutations at different sites in the protein.  The researchers measure the binding energy effect of a mutation at one position (e.g., position 76) in the original protein, and then measure it again in a protein that already has a second mutation at a different site.  The difference between these energy effects (ΔΔG^mut) reveals whether the two sites are thermodynamically coupled. 

Figure 3B displays these experimental ΔΔG^mut values, categorized similarly to Figure 3A, showing the measured energetic coupling of various sites with position 76.  The inset in Figure 3B is an example of a binding isotherm for the wild-type PDZ domain binding to a TMR-labeled peptide.  This graph plots the fraction of protein bound to the ligand against the ligand concentration, determined here by fluorescence resonance energy transfer (FRET) efficiency, and is used to calculate the binding energies crucial for the mutant cycle analysis.

Part C brings this paper together. $\delta$ $\delta$ Gstat represent the degree of coupling and $\delta$ $\delta$ G mut represents the stickyness of the protein. This plot reveals that Rama's framwork to conduct this analysis statistically aligns with the wet lab framework. THis is significant as the statistical approach is much less expensive and time consuming but yields the same results. 

Part D is a little bit different than what we have previously seen. Instead of determining how fixing one position may affect other positions on the same protein, this figure examines the effect of one position of a protein on a residue of the protein's ligand. We can see that the $\delta$ $\delta$ Gstat is high for both position 76 with the residue on the ligand that physically binds to (touches) position 76, as well as for position 76 with another position on the ligand that is far away from the binding site. This supports the idea of long-scale communication throughout proteins, and suggests that there may be some co-evolution between proteins and ligands. This bridges this paper beyond internal residue coevolution. 

### Figure 4

Figure 4 shows a block of six protein visualisations, in columns of two. The leftmost (first) column shows a heatmap in terms of $k_B T$, illustrating the concept of energetic coupling: van der Waals forces that cause pair potential behaviours. The middle (second) column uses the same proteins, but reduces the figure to show only the energy coupling chain. The rightmost (third) column repeats the same visualisations as the middle column, but adds a small perturbation to one end of the chain. This illustrates the knock-on effect of that small perturbation across each residue.

