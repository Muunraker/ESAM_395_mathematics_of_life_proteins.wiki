## Main Papers: 
* [Levinthal (1969)](https://github.com/user-attachments/files/19397020/Levinthal_1969_FoldGraciously.pdf) - How to Fold Graciously
* [Anfinsen (1972)](https://github.com/user-attachments/files/19397022/Anfisen_1972_FormationStabilizationProteins.pdf) - The Formation and Stabilization of Protein Structure

## Paper Overviews 
(Kabir Dubey, Anthony Bartolomei, Larry Chen)
### Levinthal (1969)
Levinthal introduces the conundrum in explaining how proteins, known to have a definite 3-d structure produced from the folding of the polypeptide chain, manage to perform the process of folding into an energy minimizing structure in a reasonable time frame, despite potentially exploring an incredibly large configuration space if they are allowed to explore all their degrees of freedom fully, which Levinthal proposes can be addressed through 'local interactions' folding 'nucleation site' regions for subsequent folding to follow.
Levinthal also brings attention certain nuances to the energetics of folding, such as whether a protein's structure is metastable or even unique for that matter, as well as an unintuitive result of protein's rate of renaturation not increasing with temperature within its stable temperature range.

### Anfinsen (1972)
Regarding protein folding, Anfinsen also points out the conflict between the massive number possible configurations compared to the relatively fast folding time, suggesting that the physics of the polypeptide chain interacting with its surroundings lead to states on the path toward the folded structure much more probable, such as local folding of a 'native format' that acts as a nucleation site for the rest of the protein to fold. While the 'native format' segments can experience flickering into a 'random format', Anfinsen shows that the functionality comes from the 'native format'.

## Figures
### Levinthal Figure 1
(Nicole Qian, Jake DeRiseis, Alexander Barb)

Figure 1 displays a planar section consisting of two residues (notable since there are two NH groups present within the dashed-line denoted area). It demonstrates how this two-residue group has conjugation of electrons in pi-bonds that stabilize the entire group by restricting its movement. This is an example of how we can use bonding chemistry, with its knowledge of bond lengths and angle measurements, to limit the degrees of freedom possible for a protein of specific residues to fold. It is a first step to using physics as a means to model and predict protein folding based off of primary structure (the amino acid sequence).

The second figure has an x-axis of temperature in celsius, and the y-axis is the rate of renaturation, or refolding for the protein that was unfolded. The optimum rate of refolding occurs at 37 degrees, which is also the average human body temperature, and the range of refolding is very narrow. 

Figure three modifies the argument presented with the previous figure by demonstrating that the optimal rate of refolding in a slightly mutated system occurs within a lower temperature range than the unutated dimeric enzyme. Despite this, both proteins exhibit the same function within the organism, making two interesting points about protein folding kinetics and thermodynamics. Firstly, slight mutations and perturbations within peptide systems can lead to different folding dynamics --- even for resultant protein structures that serve the same biological purpose. Secondly, the result of different conditions yielding similar protein structures suggests that many proteins may reach a metastable state upon folding. 

It's interesting that the the upper half of the curve also decreases (symmetric to when temperature lowers), rather than increasing as would be intuitive, considering the fact that the jigs would be greater at increasing temperatures, making it faster to reach the point of lowest free energy. Thus, the metastable point might not be the one of lowest free energy, and jigs that are too big will not be able to reach this point, explaining the dropoff rather than continued increasing rate of renaturation in the graphs.

### Anfinsen Figure 5
(Jillian Tabak, David Krasowska, Jeremy Kim)
 
This figure describes the rate of both denaturation and renaturation of nuclease by measuring the fluorescence emitted by a single tryptophan residue. The x-axis is the pH level of the environment that the nuclease was in, and the y-axis shows the intensity of the fluorescence emission at a specific wavelength. Higher emission intensity indicates that the protein is formed, and low emission indicates that the protein has been denatured. This is because when the tryptophan is not buried in the hydrophobic environment of the native nuclease structure, it can dissipate energy through other mechanisms. Contrastingly, when buried in the natively folded protein, the tryptophan’s only option is to emit light, meaning greater intensity of emission fluorescence occurs when the protein is in its intact native structure. The white dots represent the addition of acid, the protein starting fully formed and then being denatured, while the black dots represent the addition of base, protein starting denatured then renaturing. 

The corresponding null hypothesis experiment to this figure would involve measuring the emission of an isolated tryptophan while changing the pH of the solution. In comparison to this theoretical experiment, Figure 5 shows a “marked enhancement”, as Anfinsen writes, in the intensity of fluorescence emission. This demonstrates that the tryptophan is able to act as a nucleation site, meaning it is buried during the first, faster step, before the rest of the protein “searches” for its native configuration. 

Moreover, it’s notable that the black and white data points follow nearly exactly the same pattern. This suggests that the nuclease has only a single possible configuration at each pH, and thus that it unfolds in the exact same way that it re-folds. 

### Anfinsen Figure 6
(Sawyer Madison, Noah Oxfeld, Yixuan Wu)

This figure describes the renaturation of acidified nuclease caused by increasing the pH of the environment around the previously denatured protein. The x-axis is the time during which the reaction occurs. It is important to note that the timescale for this folding is milliseconds, which Anfinsen argues is far too fast to be a random search through all confirmations. This observation forms a key component of his argument for nucleation cascades. The y-axis is the difference between the total increase in fluorescence throughout the reaction and the increase in fluorescence at a specific time, plotted on a logarithmic scale. This fluorescence is a reasonable measure of protein folding progress because the tryptophan residue being observed becomes increasingly fluorescent as it is "buried" in a hydrophobic environment interior to the protein where there are fewer pathways to dissipate energy compared to on the exterior, where polar molecule interactions, hydrogen bonding, and increased rotational freedom lead to lower fluorescence.

Between 0 and 150 ms the plot has a steeper slope than the second half of the plot. This indicates that the renaturation of the protein undergoes an initial first-order kinetic step during which parts of the protein fold more quickly, and then a second first-order kinetic step with a lower reaction rate coefficient during which the rest of the protein folds more slowly. In class, we discussed how the figure would look if the y-axis were not on a logarithmic scale: two connected exponential decay curves of the form dy/dt = -kx, where k is some constant. The first curve (which has a steeper slope on the log scale) would have a larger value of k.

Anfinsen also explains that "the first rapid process was temperature-independent (and therefore presumably an entropically driven mechanism)." Overall, this figure supports his claim that initial folding events are nucleation sites for subsequent folding.


### Anfinsen Figure 8
(Paul Ge, Pierce Dillon, Benjamin Coveler)

Description: This figure uses a coarse-grained model of two 'bits' of sequence in a protein chain. One bit represents a block of amino acids. We consider this figure in three sections:
- The bottom-most row shows two 'random'-format bits.
- The middle row shows two 'native'-format bits. We use 'native' as a shorthand for 'conforming to the final configuration'.
- The top row models a fully-folded protein, showing that the bits are in the same order while the secondary and tertiary structures change.

As the system evolves through time, the two bits in the random-format string may change state independently of each other. This is indicated by the bidirectional arrows for each bit. Once both bits are in the native format, the string may undergo a rapid cascade into the final folded state if nucleation occurs. The single bidirectional arrow here indicates that the protein folds as a whole. It is thermodynamically impossible (by the principle of detailed balance) that the process may go only towards folding and not in reverse. Still, the magnitude of transition towards folding is significantly larger than the magnitude of the reverse (unfolding) process.

### Anfinsen Figure 10
(Achilleas Mittaris, Yiyao Du, Reed Gunn, Ke Li)

The x-axis of Figure 10 represents the time, and the y-axis represents the absorbance at 260 nm, which effectively measures the amount of enzymatic activity occuring. 

Figure 10 is highly connected to Figure 8. In Fig 8, the author proposed two important concepts: "native form" and "random form". In Fig 10, the author tries to explain these concepts with a specific example -- antibodies.  

Figure 10 shows how enzyme activity of nuclease changes over time in the presence of different antibodies. Only the antibody raised against the native form of fragment 99–149 causes a rapid loss of activity, while the antibody against the random form has no effect(as compared to the no-antibody control case). This demonstrates that the 99–149 region adopts a specific folded structure in the active enzyme that is essential for its function.

This experiment cleverly utilizes antibodies as highly specific probes. The inhibiting antibody, anti-[fragment (99-149)n], was isolated from antibodies raised against the entire native nuclease protein and specifically binds to the (99-149) region when it adopts its 'native format'—the conformation it has within the functional enzyme.  Therefore, the observed inhibition powerfully demonstrates that this specific structure of the (99-149) region is indeed present and essential for the nuclease's activity, distinguishing it from more random conformations the isolated fragment might adopt.

The Figure in some ways explains the author's ideas of "random" and "native": a "native form" is a structure of a protein that can be identified by and cooperate with other proteins (in this example this "other protein" is nuclease) and perform its function (which, in this example, is to bind and inhibit the nuclease); otherwise the structure would be called "random." 

Aside from that, the figure also supports Anfinsen’s central claim: protein function depends on the correct three-dimensional folding of specific sequences, and this folded structure is encoded by the amino acid sequence itself. The figure is a visual confirmation that structure matters more than sequence alone — it makes the abstract concept of “sequence determines structure, and structure determines function” tangible and testable through antibody-based inhibition.

### Anfinsen "Explanation of Plate 2"
(Trayi Sharma, Isaac Meite, Aaryan Agrawal) 

Description: Plate 2 shows two overlapping X-ray images: one from the original nuclease protein and one from the reassembled version made from two separate pieces. The spots in both images look almost the same, which means the reassembled protein folded into the same shape as the original. This is important because it proves that proteins can fold correctly just from their sequence, even after being cut into parts. Anfinsen includes this in the paper as it supports the main idea of the paper. This being that the instructions for protein folding are built into the amino acid sequence itself, along with the environment the protein is in.

Some of the implications of this finding include that now people may be able to recreate certain enzymes from just having the parts of them. This also moves one step closer to fully understanding other properties of protein folding, which may inform something like function in the far future. One question this paper leaves is whether the folding process happens the same way during reassembly as it does during normal synthesis in the cell. Since this experiment was done in vitro using fragments, it raises the idea that proteins might have multiple folding pathways that all lead to the same final structure. This distinction may or may not be important because maybe we only need the final structure. However, if we want to have full control and understanding in protein design, understanding how it is assembled is important.
