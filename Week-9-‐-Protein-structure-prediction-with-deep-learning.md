### Main Paper: 
* [Jumper et al. (2020)](https://github.com/user-attachments/files/19542253/Jumper_2020_AlphaFold2.pdf) - Highly accurate protein structure prediction with AlphaFold

## Summary:

## Figures:

### Figure 1
Figure 1a shows the performance of the top 15 protein structure prediction models in the CASP15 competition, showing that AlphaFold is far and away more accurate than the other competitors at nearly under 1 angstrom while the next best competitor is almost 3 angstroms in terms of the median of the carbon-backbone-based C$alpha$ root-mean-square-distances found for the proteins in the dataset. 

In figures b-d, AlphaFold shows highly accurate predictions for both the carbon backbone and sidechain positions, even performing well at predicting the folding of large proteins with many structural elements.  

In figure e, the structure of the machine learning algorithm used is outlined, where a preprocessing stage for a sequence encodes evolutionary information into the MSA and pair correlations into the pair representation. The data first goes through Evoformer blocks that use attention to identify important features while a subsequent structure module uses the intermediate representation to predict a structure. Information at each stage is also mixed/recycled back in at subsequent stages to refresh to provide information from previous cycles to later ones before the structure is predicted.

### Figure 2
Figure 2a shows a histogram of backbone prediction errors across 3,144 new PDB proteins that weren’t seen during training. The x-axis is the Cα RMSD for the best-aligned 95% of residues, and the y-axis is the fraction of proteins in each bin. Most proteins fall in the 1–2 Å range, meaning AlphaFold is consistently achieving near-atomic accuracy on unseen proteins.

Figure 2b plots the fraction of correct side-chain rotamers (y-axis) against backbone accuracy measured by lDDT-Cα (x-axis). It shows that side-chain accuracy stays low at first, then rapidly improves once backbone predictions are locally accurate (above ~70 lDDT-Cα). The trend is nonlinear because side chains only become reliable when the local backbone geometry is already very good.

Figure 2c compares AlphaFold’s internal confidence score (pLDDT on x-axis) with the true per-residue accuracy (lDDT-Cα on y-axis). There’s a strong linear relationship, meaning AlphaFold can reliably predict how accurate each part of its structure is. This is important because it lets users know which parts of the structure to trust without needing experimental data.

Figure 2d compares the predicted global TM-score (pTM, x-axis) to the actual TM-score (y-axis), which measures how well the overall 3D structure matches the real one. The correlation is strong (r = 0.85), showing that AlphaFold can also estimate the overall quality of its predictions, including domain placement, not just local geometry.

Domain accuracy refers to how correctly the individual compact structural units (domains) of a protein are predicted, while domain packing describes the accuracy of their relative arrangement in 3D space. Figure 2a's C_alpha metric is sensitive to both, meaning that higher errors can stem from inaccuracies within a domain or incorrect orientations between otherwise well-predicted domains. The non-linearity in Figure 2b underscores that a stable backbone scaffold is a prerequisite for correct side-chain placement, reflecting fundamental protein folding principles where local structure dictates finer details. The linear trend in Figure 2c is highly desirable because it validates AlphaFold's self-assessment of local accuracy (pLDDT), which is crucial for guiding researchers on which parts of the predicted structure are reliable for further study or hypothesis generation. Figure 2d then extends this reliability assessment from local regions to the entire protein's fold (TM-score), confirming AlphaFold’s ability to also predict the global quality, including the correct three-dimensional placement of multiple domains, which is critical for understanding a protein's overall architecture and function.

### Figure 3

Figure 3a zooms in on the Evoformer block and the structure module, which were introduced in Figure 1e. Evoformer is a key component of AlphaFold’s architecture, designed to process evolutionary and structural information to predict protein structures with high accuracy. In brief, the Evoformer works with two representations of proteins: the MSA representation and the pair representation. The MSA representation captures evolutionary relationships between residues using multiple sequence alignments (MSAs). The pair representation encodes spatial relationships between residues, treating them as edges in a graph. The Evoformer in the original AlphaFold2 used at CASP14 is 48 layers deep. Each of the Evoformer blocks is a module that processes and updates either the MSA or the Pair representation. Each block does the same kind of operations, but operates on updated versions of the MSA and pair representations from the previous block. The Evoformer performs the following iterative update:

1. MSA attention: exchanges information across sequences to capture evolutionary constraints. Each Evoformer block updates this representation through:

* Input MSA: Raw multiple sequence alignment data including the number od aligned sequences (rows symbolized by s), the number of residues (columns symbolized by r) and the feature dimension (symbolized by c).

* Self Attention: A way for a model to decide which parts of its input are most relevant to each other, and how much to "focus" on them when making predictions.

*  Row-wise Attention with Pair Bias: Applies self-attention across different sequences(rows) at a fixed residue position i. Then for the fixed column i it looks at all the sequences n=1,..., N and for that position, it compares the same site across multiple homologs. This mechanism allows the model to focus on sequence variations that are structurally relevant. For example if position i is highly conserved across variations it infers that it is probably important structurally or functionally. Furthermore, if positions i and j co-vary they are often in contact in 3D.

*  Column-wise Attention: Applies self-attention across residue positions within each sequence, enabling the model to capture long-range dependencies along within a single protein sequence. For example, beta-strands that are distant in sequence may fold close together. This step helps identify sequential structure (secondary structure patterns, conserved motifs) across each sequence in the MSA.

*   MSA Transition: A feed-forward network is applied to each position to introduce non-linear transformations and enhance feature representations. Each C-dimensional feature vector at (n,i) is passed through a small neural network (usually a two-layer ReLU MLP). This lets the network mix and transform features — like creating higher-level abstractions from the raw attention outputs. This is done because after attention, the model has new context. The MLP gives it nonlinearity and flexibility to refine or compress that context.

* Output MSA: Only the first row of the MSA representation corresponding to the query sequence(the actual protein we want to fold). The rest of the rows are homologous sequences so they are useful for learning but not the target prediction. 

2. Pair update: ensures consistency in spatial relationships using triangle multiplicative updates, inspired by the triangle inequality in geometry

* Input: The pair representation is a 3D tensor of shape rxrxc where r is the length of the protein (number of residues). Each entry at (i,j) holds a feature vector of dimension C, which aims to encode the spatial and geometrical relatioship between residue i and residue j( how likely residue i is to be near residue j and how they are oriented relative to each other). 

* Triangular Multiplicative update(triangle multiplication): This operation is used to refine the pair representation at (i, j), which encodes the spatial relationship between residues i and j. The core idea is that if residue i is close to residue k, and residue k is close to residue j, then residues i and j might also be spatially related. To update the relationship (i, j), the network considers all possible third residues k that form triangles with i and j. There are two types of updates based on the direction of the path through k: Outgoing: i to k to j (i -> k -> j), where both edges are directed away from i. Incoming: i from k from j (i <- k <- j), where both edges are directed toward i.Using both types is important because residue relationships in proteins are not symmetric, and spatial geometry is directional — the influence of i on j is not necessarily the same as j on i.

* Triangle Self-Attention: This operation is also applied to the pair representation (i, j). It is based on the idea that if residue i interacts with both residues j and k, then the relationships (i, j) and (i, k) are not independent and should inform each other. Triangle self-attention enforces consistency among all such relationships that involve a common residue. There are two variants of this attention: Starting node self-attention: Fix residue i and consider all pairs (i, j), (i, k), etc. — that is, all edges that start from i. Each pair (i, j) is updated by attending to all other pairs that also start from i. Ending node self-attention: Fix residue i and consider all pairs (j, i), (k, i), etc. — that is, all edges that end at i. Each pair (j, i) is updated based on the others ending at i. These self-attention mechanisms allow the network to learn valid geometric relationships, suppress conflicting predictions, and create a spatially coherent neighborhood around each residue. They are especially useful for modeling physically plausible angles and local 3D structures in proteins.

* Output pair representation: At the end the pair representation becomes a refined map of likely spatial relationships between residues. It contains information like: Predicted distances between residues, Orientation and geometry clues (angles, directionality), Signals about hydrogen bonding, contact, and beta-sheet pairings. So it's essentially a latent 2D blueprint of the 3D protein fold.

3. Outer product mean: links MSA and pair representations, allowing evolutionary signals to influence spatial reasoning
* The Outer Product Mean takes information from the MSA to update the pair representation. For each pair of residues i and j, it looks at how their features interact across all aligned sequences by computing outer products. These outer products are averaged to capture how residues i and j co-evolve. This averaged result is used to update the model's belief about how likely residues i and j are to be close in 3D space.

Figure 3b explains how the pair representation is crucial for capturing residue-residue interactions within a protein. This representation can be interpreted as a graph, where residues are nodes and edges encode spatial or evolutionary relationships. Figure 3b specifically maps the pair representation to directed edges in a graph, demonstrating how AlphaFold reasons about spatial constraints during protein folding.

Figure 3c describes the triangle multiplicative update. This update ensures that relationships between three residues remain consistent with spatial geometry. The triangle inequality dictates that the sum of two edge lengths must be greater than or equal to the third edge, providing a geometric constraint on the set of possible residue positions.

Figure 3d shows the structure module, which converts learned representations into Cartesian 3D coordinates. It takes three inputs:
1. Single representation (from the MSA encoding)
2. Pair representation (residue-residue relationships)
3. Backbone frames and residue positions (geometric inputs)

Figure 3d also shows the invariant point attention mechanism. Invariant point attention, or IPA, refines protein structures predicted by the model. It ensures that the attention mechanism remains invariant under global Euclidean transformations, meaning it doesn't change if the protein is rotated or translated in space. Instead of just attending to sequence-based features, IPA operates on frames representing protein residues in 3D space, and ensures that any learned representations are consistent regardless of its provided orientation.

Figure 3e introduces the residue gas concept, in which each residue is treated as a free-floating rigid body instead of being constrained by backbone connectivity. This allows for local refinement without maintaining peptide bond constraints. After final processing, the model ensures realistic protein geometry.

### Figure 4

### Figure 5
In Figure 5a, the x-axis shows the effective depth of the multiple sequence alignment (MSA) for each residue (median Neff, on a log scale), and the y-axis shows the backbone prediction accuracy measured by lDDT-Cα. The blue line corresponds to proteins with high template coverage (more than 60% of the chain covered by templates at ≥30% sequence identity), while the orange line is for proteins with low template coverage (less than 30%). The “threshold effect” they mention is the observation that accuracy improves quickly as you go from very shallow MSAs up to around 30–100 effective sequences, but adding more sequences beyond that gives only small further gains. The shaded bands around each curve represent the 95% confidence intervals estimated via bootstrap sampling, so they show how certain those average lDDT-Cα values are. And by “template coverage of sequence identity,” they simply mean the fraction of the protein’s length for which you can find a known structure (template) that aligns with at least that percentage of identical residues.