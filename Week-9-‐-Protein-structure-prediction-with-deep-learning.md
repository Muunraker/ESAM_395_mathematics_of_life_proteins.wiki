### Main Paper: 
* [Jumper et al. (2020)](https://github.com/user-attachments/files/19542253/Jumper_2020_AlphaFold2.pdf) - Highly accurate protein structure prediction with AlphaFold

## Summary:

## Figures:

### Figure 1

### Figure 2
Figure 2a shows a histogram of backbone prediction errors across 3,144 new PDB proteins that weren’t seen during training. The x-axis is the Cα RMSD for the best-aligned 95% of residues, and the y-axis is the fraction of proteins in each bin. Most proteins fall in the 1–2 Å range, meaning AlphaFold is consistently achieving near-atomic accuracy on unseen proteins.

Figure 2b plots the fraction of correct side-chain rotamers (y-axis) against backbone accuracy measured by lDDT-Cα (x-axis). It shows that side-chain accuracy stays low at first, then rapidly improves once backbone predictions are locally accurate (above ~70 lDDT-Cα). The trend is nonlinear because side chains only become reliable when the local backbone geometry is already very good.

Figure 2c compares AlphaFold’s internal confidence score (pLDDT on x-axis) with the true per-residue accuracy (lDDT-Cα on y-axis). There’s a strong linear relationship, meaning AlphaFold can reliably predict how accurate each part of its structure is. This is important because it lets users know which parts of the structure to trust without needing experimental data.

Figure 2d compares the predicted global TM-score (pTM, x-axis) to the actual TM-score (y-axis), which measures how well the overall 3D structure matches the real one. The correlation is strong (r = 0.85), showing that AlphaFold can also estimate the overall quality of its predictions, including domain placement, not just local geometry.

### Figure 3

3a: What part of figure 1e is this representing? Why focus on this specific part? 
3b: Why use a pair representation? How do we interpret this as a graph? 
3c: How is this motivated by the triangle inequality on distances?
3d: What does this module do? What are the three inputs? 
3d: What is “invariant point attention”? 
3e: Why do they use a “residue gas” representation? 

### Figure 4

### Figure 5