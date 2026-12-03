## Week 1: Environment Setup
- **Date:** [8/24/26]
- **OS Environment:** [Windows WSL Ubuntu]

### Completed Tasks
- Installed Unix terminal tools and configured Conda.
- Initialized `evo-genomics-notebook` GitHub repository.

## Week 2-4: RStudio Work
- **Date:** [9/24/26]
- **OS Environment:** [RStudio]
Completed work on RStudio
[Figure1_PCA_Ordination_Cleaned.pdf](https://github.com/user-attachments/files/32591776/Figure1_PCA_Ordination_Cleaned.pdf)
[iris_sepal_scatter.pdf](https://github.com/user-attachments/files/32591779/iris_sepal_scatter.pdf)
[master_metadata_scut_2026_07_27.csv](https://github.com/user-attachments/files/32591783/master_metadata_scut_2026_07_27.csv)

1. Based on the figure, I would say the Ohio/Virginia subpopulations are more scattered, indicating higher genetic diversity, but the more clustered areas are more expected to be heterozygous, given that their maximum genetic variance all converge on a single point. Additionally, a slight majority of the inbreeding coefficients would be negative, meaning there is a slight excess of heterozygotes.

2. load("C:/Users/mschr/OneDrive/Documents/~evo-genomics-notebook/evo-genomics-notebook/my_workspace.RData")
> load("~/~evo-genomics-notebook/evo-genomics-notebook/my_workspace.RData")
> load("~/~evo-genomics-notebook/evo-genomics-notebook/my_workspace.RData")
> my_table <- data.frame(
+     Locus = c("Locus1", "Locus2", "Locus3"),
+     Ho = c(0.90, 0.60, 0.35),
+     He = c(0.85, 0.10, 0.45)
+ )
> my_table$Ho_He_Ratio <- my_table$Ho / my_table$He
> print(my_table)
   Locus   Ho   He Ho_He_Ratio
1 Locus1 0.90 0.85   1.0588235
2 Locus2 0.60 0.10   6.0000000
3 Locus3 0.35 0.45   0.7777778

I was able to add another column using this method
diversity_summary$Sample_Size <- c(1.0588235,6,0.7777778)
> print(diversity_summary)
   State         Ho         He       Fis Ho_He_Ratio Sample_Size
OH    OH 0.03450745 0.07198302 0.4687619      0.4794   1.0588235
VA    VA 0.03671553 0.08497867 0.4264113      0.4321   6.0000000
WV    WV 0.05583188 0.06413520 0.1307114      0.8705   0.7777778

3. I would say the S. saxatilis population, in terms of genetic locus are more clustered around 0 regarding diversity, indicating that their alleles are more constant among generations with slight fluctuations. Additionally, among states, the subpopulations in West Virginia seem to be more consistent based on their frequencies, whereas Ohio and Virginia seem slightly more scattered, indicating a greater fluctuation in allele frequencies among those states.

## Week 08‐09: Genomic data and population genomics
<img width="430" height="318" alt="PCA Plot 12126" src="https://github.com/user-attachments/assets/3d413e65-eb33-4d8a-a636-da34c4ebcb98" />
<img width="430" height="318" alt="Heatmap 12126" src="https://github.com/user-attachments/assets/98b4f8de-efff-4097-b5bb-2d2483804f67" />
<img width="949" height="484" alt="image" src="https://github.com/user-attachments/assets/eb9022dd-e420-4186-a3c2-1c3b4d2cfaf4" />
<img width="430" height="318" alt="Locus 12126" src="https://github.com/user-attachments/assets/20ce076e-faa3-4560-82d2-9cca43512601" />
<img width="430" height="318" alt="Isolation by Distance 12126" src="https://github.com/user-attachments/assets/76461e03-855c-4476-9b8a-ea6bef23082a" />

Questions
A. A BAM file is a binary alignment map file that contains information about sequence reads and their alignment regarding the reference genome. A VCF file is a variant cell format file that consists of genetic variants compared to a reference genome. You can view both a BAM file and a VCF file from the command line.
B. Based on the PCA clustering and Fst heatmap, none of the populations have high degrees of differentiation, as the values in the heatmap are negative/zero and the data points on the PCA plot overlap each other. PC1 does not appear to separate geographically or by regional lineages as that 62.21% variance with the OH-LV sample seeming to influence the variation as an outlier.
C. In an Fst outlier scan, an SNP with a high Fst value suggests that a specific gene location differs at a higher rate between populations than on a genome-wide scale. To rule out genetic drift as the primary cause of that high Fst value at that locus, I would compare it to the genome-wide Fst value as well as to other SNPs to determine whether or not it is an outlier.
D. OH-LV shows evidence of non-random mating or selection favoring heterozygous genotypes. VA-BHG and WV-SR show no variance in Fis across loci because, with the graph being at zero, it indicates that there is no random mating or selection.

Independent Challenge

<img width="422" height="107" alt="image" src="https://github.com/user-attachments/assets/b73edc11-4d7c-4837-b047-61be21a23363" />
<img width="423" height="104" alt="image" src="https://github.com/user-attachments/assets/c5e979bf-9305-4d4f-a3ca-0d77468d7ef5" />
<img width="422" height="105" alt="image" src="https://github.com/user-attachments/assets/141d376b-2aea-435c-b4d0-cba036fabef0" />
<img width="428" height="380" alt="image" src="https://github.com/user-attachments/assets/635e9215-a87c-434a-a85b-eff56e3dd6e9" />
<img width="418" height="195" alt="image" src="https://github.com/user-attachments/assets/a93d2158-2f05-4e2d-b0fe-111feea96626" />

## Week 11‐12: Phylogenomics, concatenation, and coalescent analysis
<img width="428" height="380" alt="image" src="https://github.com/user-attachments/assets/9b6e6110-3ef5-4057-9f2c-20722bb27c6c" />
<img width="429" height="379" alt="image" src="https://github.com/user-attachments/assets/ef1c8792-b0e1-4385-bafa-5b052c6a1190" />
<img width="428" height="380" alt="image" src="https://github.com/user-attachments/assets/ff030493-8bbb-4a2f-83f2-175b6ee33e88" />
<img width="428" height="381" alt="image" src="https://github.com/user-attachments/assets/bb9cbc07-5e33-468d-a69f-a57b79e48a95" />
<img width="426" height="378" alt="image" src="https://github.com/user-attachments/assets/be61cacc-7456-4e71-969f-23d79ca4fc7f" />
<img width="428" height="377" alt="image" src="https://github.com/user-attachments/assets/0896d3df-98b6-48b4-b4f1-33a8a470ee7c" />
<img width="425" height="380" alt="image" src="https://github.com/user-attachments/assets/ad82831c-0929-4a19-a8b8-4b342a194f30" />

Questions
1. Based on the 5-gene and 272-gene ASTRAL species trees, the node support values increase, and the Q2 (alternative 1) and Q3 (alternative 2) values in the pie chart increase, while Q1 (main topology) decreases. 5 loci are insufficient for summary coalescent methods because the sample size is too small to determine the accuracy of lineages with 272 loci accounting for more variability.
2. Looking at the Corallorhiza-maculata-var-mexicana_S17 node, Q2 and Q3 are relatively equal to each other. This suggests that those two represent a classic ILS rather than introgression, hybridization, or a systematic error.
3. The node dividing Corallorhiza-maculata-var-occidentalis_S15 and Corallorhiza-maculata-var-maculata2_S36 from Corallorhiza-mertensiana_S30 has an ASTRAL value of 0.401283 that differs from the supermatrix value of 70. Yes, the supermatrix tree shows 100% Ultrafast Bootstrap support for a node that exhibits high quartet discordance in ASTRAL. Supermatrix analyses can yield high support for incorrect topologies in the presence of ILS because even if the gene alignments are based on mathematical logic, what actually occurs historically in reality cannot be known for certain.
4. I can, and the genus that appears to be paraphyletic is Oreorchis. It is discussed in the Bot J Linn Soc paper as the authors conducted nuclear-based analyses that suggest that Corallorhiza is monophyletic while Oreorchis is paraphorletic as it diverges from Corallorhiza, meaning not all of the species associated with a common ancestor for that genus are accounted for.

## Week 13‐14: Ancestral character state reconstruction

Troph asr
<img width="2400" height="2800" alt="troph_asr" src="https://github.com/user-attachments/assets/76fd36fd-3faa-4a4b-a523-bf64bb914951" />
Troph simmap
<img width="2400" height="2800" alt="troph_simmap" src="https://github.com/user-attachments/assets/24402c1f-2ab5-4627-9d17-63c2b595b389" />
Callus asr
<img width="2400" height="2800" alt="callus_asr" src="https://github.com/user-attachments/assets/d8aeefdd-9ec3-40a5-938d-2c5ac66073cc" />
Mentum asr
<img width="2400" height="2800" alt="mentum_asr" src="https://github.com/user-attachments/assets/dc4afa43-1ebc-4efe-acff-c1d79a013e8b" />
ltype asr
<img width="2400" height="2800" alt="ltype_asr" src="https://github.com/user-attachments/assets/2b2b2153-7b79-4bdb-bc87-9839acab9519" />
lobe asr
<img width="2400" height="2800" alt="lobe_asr" src="https://github.com/user-attachments/assets/0992839e-bb05-4753-8abc-031d87c50a71" />

1. Based on the results, ER receives higher AIC weight. This indicates that the floral structures were gained and lost at similar rates because the numerical results do not indicate any massive differences.
2. Full mycoheterotrophy independently evolved from partial mycoheterotrophy two times in Corallorhiza. 
3. The most likely trophic mode for the ancestor or Coralloriza is the partial myocheterotrophy mode. The Coralloriza striata is most likely fully myotechetoerotphy mode, with the C. macaluta species being mixed between both modes.
4. I could see ancestral reconstruction helping with my research involving yeast. This is because if I needed to look at different mutants or altered genes, I could determine how frequently a trait or function has occurred within the species.
