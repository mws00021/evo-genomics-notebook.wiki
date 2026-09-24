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