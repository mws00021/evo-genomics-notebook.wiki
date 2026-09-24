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

1. Based on the figure, I would say the Ohio/Virginia subpopulations more scattered, indicate higher genetic diversity, but the more clustered areas are more expected to be heterozygous given their maximum genetic variance all converge on a single point. Additionally, most of the inbreeding coefficients would be positive, meaning their is a deficiency in heterozygotes.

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