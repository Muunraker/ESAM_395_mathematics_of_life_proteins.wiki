### Main Paper: 
* [Marks et al. (2011)](https://github.com/user-attachments/files/19542232/Marks_etal_2011-3d-structure-from-evolutionary-seq-variation.pdf) - Protein 3D Structure Computed from Evolutionary Sequence Variation

## Summary:

## Figures:

### Figure 1

### Figure 2

### Figure 3

### Figure 4

### Figure 5

### Figure 6

Figure 6 in Marks _et al_.'s study evaluates various statistical models for predicting residue-residue contacts in proteins. The results highlight that global models, such as BNM and DI, consistently outperform local models (MI and SCA) in terms of true positive rates. The global models successfully reconstruct 3D structures that align with observed crystal structures. The proportion of true positives is determined by ranking predicted residue pairs based on their statistical association and comparing them to experimentally solved crystal structures. Predictions are considered accurate if the residue pairs fall within a specific atomic distance threshold.

The trends in Figure 6A are not strictly monotonic because lower-ranked constraints introduce false positives, which in turn disrupt prediction accuracy. Initially, adding constraints improves true positive rates, but as spurious correlations accumulate, fluctuations arise, particularly for local models that lack mechanisms to filter out indirect correlations. Additionally, the study contrasts SCA and DCA models, showing that SCA (which assesses residue covariation independently) performs worse than global approaches like DCA and DI. Since DCA ensures statistical consistency across all residue pairs, it produces more reliable contact maps and ultimately leads to more accurate 3D structural predictions.
