### Main Paper: 
* [Ranganathan et al. (1999)](https://github.com/user-attachments/files/19542211/Ranganathan_etal_1999-statistical-couplings-analysis.pdf) - Evolutionarily Conserved Pathways of Energetic Connectivity in Protein Families

## Summary:
Insert Discussion of the paper's approach/definition of energy distribution and energetic coupling.

Ranganathan's approach, as described above, gives unique insights into protein "co-evolution". By comparing residue sequences of specific families and classes of proteins to a large database of known proteins, we can learn useful information about the importance of residue species at certain sites and how different site pairs are statistically coupled to the structure and function of the protein family of interest. This can help us understand the subtleties of what characteristics of a family's sequence have allowed them to co-evolve for similar functions.

The approach outlined in this paper shows that simple statistical analysis can provide key information on what residues are significant for a particular protein's structure and function. Aside from experimental validation, this method does not need large amounts of experimentation, synthesis, and characterization in order to understand what makes a protein unique. This is an efficient way to develop hypotheses for experiments to further probe the information recovered from this analysis.


## Figures:

### Figure 4
The part A figures depicts how two ranking methods compare against the rmsd error of predicted vs. x-ray crystallography recovered data. 
The top-ranked predictions used their protein geometry-based ranking method, while TM-score is a recent but established method for evaluating the accuracy of the prediction. For the shown proteins, the ranking method shows comparable correlation with rmsd error as the scoring method, but it achieves this with just the predicted structure. Based on this, the ranking method could be used to assess model predicted structures for accuracy. However, the three plots in part B indicate that these scores are based on the best scoring predicted structures. While it generally scores more accurate structures highly, this is not reliably the case. The highest scoring protein in all three cases happened to be quite accurate, but more accurate structures did score lower while less accurate structures also scored higher than those structures. This may be a result of the ranking method having its own 'local minima' that certain structures fall into despite not being most optimal. While still potentially useful for blind model prediction as the overall error-minimizing and score-maximizing trend is present, this evidence indicates that a decent number of structure predictions should be scored to avoid finding a non-minimum error structure.

### Figure 5
These three figures (for three different proteins) are visual representations of the accuracy of the top-ranked prediction simulation discussed in this paper. The gray represents contacts between positions of the protein's crystallized structure, as seen via experimentation. The red represents the DI (direct information) constraints from statistical analysis, that are inputs of the simulation. The blue represents contacts as predicted by the simulation. We can see that the blue appears to be relatively accurate, as it overlaps much of the gray. It is also important to note that the simulation can make accurate contact predictions in locations where a DI constraint was not input. Additionally, the simulation can accurately predict no-contact positions where an incorrect DI constraint was input. 
 
Figure 5 is different from figure 3. While both figures include DI constraints predicted from statistical analysis, as well as the experimental contacts of the crystalized proteins, the last piece of information is different. Figure 3 includes MI (mutual information) contacts, while figure 5 includes simulation predicted contacts. Finally, figure 3 does not include the protein Trypsin, which is included in figure 5.
