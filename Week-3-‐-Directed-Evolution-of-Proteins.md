### Main Paper: 
* [Arnold (1998)](https://github.com/user-attachments/files/19396995/Arnold_1998_DesignDirectedEvolution.pdf) - Design by Directed Evolution

## Paper Overview
The paper explains how scientists can “train” proteins to do new jobs by imitating the way proteins evolve in nature. When this paper was written, "rational" protein design was the focus, which involves using chemistry and physics to attempt to predict protein function purely based on its structure. Due to the limitations of our knowledge about the physics occurring at this scale and the vastness of protein space (20^300 for a 300 amino acid protein), this is extremely difficult and often fails. In a method called "directed evolution," researchers allow point mutations in the DNA encoding a protein to subtly alter protein structure, then screen for the versions with improved function. When iterated many times and generations, this step-by-step process can quickly create enzymes that survive harsh solvents, tolerate heat, or speed up industrial reactions as compared to the wild-type proteins. The paper describes both "asexual" evolution (sequential rounds of random mutagenesis) and "sexual" evolution (recombining beneficial mutations from multiple parents through DNA shuffling and other techniques).

Arnold shows that this evolutionary shortcut succeeds where rational design falls short; to this day, directed evolution is the closest the scientific community has come to engineering proteins. She also demonstrates how directed evolution can provide scientific insights into protein structure-function relationships, such as revealing that beneficial mutations often occur on the protein surface and can be located far from the active site. As big of a breakthrough as this technique was, it does not eliminate the need for further research in rational design. The main flaw of directed evolution is that it requires "small steps" (one or very few changes to structure per iteration) to ensure screening turns up an improved structure occasionally. Another significant limitation is the "screening bottleneck" - while millions or billions of variants can be created, researchers can typically only test thousands for the desired property. As such, crossing deep "valleys" in protein space is unlikely, and so all proteins engineered through directed evolution will always bear resemblance to the wild-type protein, and a protein cannot be designed to have entirely novel properties that would require multiple simultaneous mutations.

## Figures


### Figure 1
(Reed Gunn, Kabir Dubey, Anthony Bartolomei)

Both panels plot the progress of four successive rounds of directed evolution (x-axis) against an enzymatic performance metric (y-axis) under different DMF concentrations.

### Figure 2
(Jack DeRiseis, Paul Ge, Noah Oxfeld)

In this figure, we start with parent proteins located within the circle and explore the distribution of mutated proteins in terms of their stability and activity. The direction of the pointer indicates the desired improvement we aim to achieve. However, there is a clear trade-off between the stability and activity of the mutated proteins, as shown in the two boxes: mutated proteins with higher stability tend to have lower activity, and vice versa.

We were also asked to describe the following terms: library, stabilizing, and activating. A "library" is created when a parent protein is copied many times, and then one amino acid of each copy is mutated. This results in a library of very similar proteins with small alterations. "Stabilizing" is used to describe mutations that make the protein more stable (points above the circle on the figure), and "activating" describes mutations that make the protein more active (points to the right of the circle on the figure).

Arnold explains this figure by presenting two different lines of reasoning. The first explanation provided is one based in physical intuition about protein structure and function. She posits that we would expect a more rigid protein to not denature in higher energy environments, but that this rigidity impedes the dynamics needed to be an effective catalyst. The opposite argument can also be made demonstrating a possible trade off in activity and stability based on the physical nature of the protein. Arnold's alternative explanation of the figure is in line with the overall theme of the paper and the main ideas behind effective directed evolution. She explains the trade off using an evolutionary standpoint and states that an enzyme that mutates within a hot environment will develop favorable mutations for thermal stability and not room temperature activity. This means that trade offs like the one shown in the figure are due to pressure from natural selection, and that favorable mutations are more likely to occur to fit the environment they occur within and not an unrelated environment.


### Figure 3
(Alexander Barb, Jeremy Kim, Benjamin Coveler)

Figure 3 may be divided into two parts (left and right sides).

On the left side, a single "parent" gene has a point mutation induced by an error-prone PCR method. The epPCR method involves adjusting the polymerase conditions (e.g., imbalanced dNTP concentrations, low-fidelity polymerase) to induce copying errors in the replication process. Repeated applications of this process creates a field of genes with single, unique point mutations. This is considered "asexual" reproduction.

On the right side, we take a "family" of these genes with the single point mutations. The genes are shuffled using a method developed by Maxygen and tweaked in-house by Arnold's lab. The shuffling involves splitting the genes between mutation sites and then reassembling the fragments. This creates a "library" of genes, each with ~3 point mutations, which can then be screened and selected for specific variants. This recombination process may be considered "sexual" reproduction.

"Sexual" reproduction speeds up the search for beneficial combinations of mutations. If two different beneficial mutations A and B are found in separate sequences, the two sequences can be recombined to produce a sequence that contains both mutations. This provides an advantage over asexual reproduction, where a sequence with mutation A would have to independently acquire mutation B. 

### Figure 4

Analyzing Figure 4 resulted in more hypothesis about the correct meaning rather than concrete answers. The figure itself details two cycles of DNA shuffling and screening that resulted in the addition of beneficial mutations and the deletion of deleterious ones. 

In the Figure legend, there are three terms: synonymous substitutions, translated substitution, and new point mutation. Synonymous substitution refers to a neutral amino acid addition - this meaning an occurrence of a point mutation that results in the addition of an amino acid that already resides on the DNA. The difference here is that this case of the amino acid results from a different combination of the base pairs. Arnold states that these synonymous substitutions are "flushed out" by recombination, despite having no impact on function. Translated substitutions are very similar to synonymous substitutions in that they both involve the change of 1 or two nucleotides - here, however, the amino acid changes with the nucleotide change. Finally, a new point mutation just means the string mutates into having a new amino acid in that area. These amino acid changes can be either deleterious or beneficial. During gene recombination from sexual evolution, the negative mutations will tend to be erased, while the beneficial mutations will become fixed in future generations. Here, the beneficial mutations were selected by choosing the proteins with the greatest increase in activity in each generation. 

### Figure 5

A central dogma for protein folding is that structure determines function. However, the 10 amino acid substitutions to increase the activity of subtilisin E in 60% DMF were all on the surface of the protein, preserving the original structure, even though the function of the protein changed. The diagram underscores why protein folding is so difficult to predict, as our thinking surrounds structure determining function.

