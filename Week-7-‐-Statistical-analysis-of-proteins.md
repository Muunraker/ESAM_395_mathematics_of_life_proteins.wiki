### Main Paper: 
* [Ranganathan et al. (1999)](https://github.com/user-attachments/files/19542211/Ranganathan_etal_1999-statistical-couplings-analysis.pdf) - Evolutionarily Conserved Pathways of Energetic Connectivity in Protein Families

## Summary:
Insert Discussion of the paper's approach/definition of energy distribution and energetic coupling.

Ranganathan's approach, as described above, gives unique insights into protein "co-evolution". By comparing residue sequences of specific families and classes of proteins to a large database of known proteins, we can learn useful information about the importance of residue species at certain sites and how different site pairs are statistically coupled to the structure and function of the protein family of interest. This can help us understand the subtleties of what characteristics of a family's sequence have allowed them to co-evolve for similar functions.

The approach outlined in this paper shows that simple statistical analysis can provide key information on what residues are significant for a particular protein's structure and function. Aside from experimental validation, this method does not need large amounts of experimentation, synthesis, and characterization in order to understand what makes a protein unique. This is an efficient way to develop hypotheses for experiments to further probe the information recovered from this analysis.


## Figures:

### Figure 1
Figure 1a through 1c all show a comparison of amino acid distribution between the eukaryotic proteins from the Swiss-Prot database and members of the PDZ family. Since the Swiss-Prot database provides a mean distribution, the black bars are the same in all three figures. Figure 1a captures the overall amino-acid distribution of the PDZ family. Figure 1b and 1c show the frequencies of the amino acids at a moderately conserved position (pos 76) and a weakly conserved position (pos 99). Figure 1b illustrates a prominent distribution of Histidine, which contrasts the distribution in Figure 1c that is more similar to the overall distribution. 

Figure 1d provides an overview of the  $\Delta$ G^stat at each different position.

Figure 1e and 1f show a colored mapping of $\Delta$ G^stat at each different position on the tertiary structure.

### Figure 2
Figure 2 shows how a perturbation of the natural distribution of amino acids at given positions of a protein structure can modify the distribution of amino acids at other positions.
Figure 2a compares the standard distributions of amino acids for positions 63 and 34 in the PDZ domain family. In the graphs, black bars represent the standard distributions at those locations, while the gray bars represent the distribution after the perturbation takes effect. In the top right, a measure of $\Delta$ $\Delta$ G stat is shown. This value represents a theoretical "energy" difference between the distributions based on the units of energy levels in the Boltzmann distribution. These locations were specifically chosen to showcase a position with very restricted choice in amino acids and one with high variation, while still being closely coupled to position 76.
Figure 2b shows this $\Delta$ $\Delta$ G stat for each of the positions in the chain given the same perturbation. The perturbation in this case is selecting only the strands that have histidine at location 76. This "deviance" from the standard PDZ domain family is measured to be 6.45 in the $\Delta$ $\Delta$ G stat measurement system.
Figures 2c through 2f show a 3D representation of the PDZ domain structure where the color from blue to red shows the measure of $\Delta$ $\Delta$ G stat at that given location. These figures show which sites might be considered "active sites", as position 76 is the binding site for these proteins. This means that when perturbed, the biggest changes would be found in the sites that are coupled to the binding site. This then implies that they too are important to function.

### Figure 4
The part A figures depicts how two ranking methods compare against the rmsd error of predicted vs. x-ray crystallography recovered data. 
The top-ranked predictions used their protein geometry-based ranking method, while TM-score is a recent but established method for evaluating the accuracy of the prediction. For the shown proteins, the ranking method shows comparable correlation with rmsd error as the scoring method, but it achieves this with just the predicted structure. Based on this, the ranking method could be used to assess model predicted structures for accuracy. However, the three plots in part B indicate that these scores are based on the best scoring predicted structures. While it generally scores more accurate structures highly, this is not reliably the case. The highest scoring protein in all three cases happened to be quite accurate, but more accurate structures did score lower while less accurate structures also scored higher than those structures. This may be a result of the ranking method having its own 'local minima' that certain structures fall into despite not being most optimal. While still potentially useful for blind model prediction as the overall error-minimizing and score-maximizing trend is present, this evidence indicates that a decent number of structure predictions should be scored to avoid finding a non-minimum error structure.


