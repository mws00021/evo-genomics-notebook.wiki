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

Independent Challenge

<img width="422" height="107" alt="image" src="https://github.com/user-attachments/assets/b73edc11-4d7c-4837-b047-61be21a23363" />
<img width="423" height="104" alt="image" src="https://github.com/user-attachments/assets/c5e979bf-9305-4d4f-a3ca-0d77468d7ef5" />
<img width="422" height="105" alt="image" src="https://github.com/user-attachments/assets/141d376b-2aea-435c-b4d0-cba036fabef0" />
<img width="428" height="380" alt="image" src="https://github.com/user-attachments/assets/635e9215-a87c-434a-a85b-eff56e3dd6e9" />


                             sample population cluster max_posterior
fastp-OH-LV-2-1     fastp-OH-LV-2-1      OH-LV       3             1
fastp-OH-LV-2-2     fastp-OH-LV-2-2      OH-LV       1             1
fastp-OH-LV-2-3     fastp-OH-LV-2-3      OH-LV       1             1
fastp-OH-LV-2-4     fastp-OH-LV-2-4      OH-LV       1             1
fastp-OH-LV-2-5     fastp-OH-LV-2-5      OH-LV       1             1
fastp-VA-BHG-DS-1 fastp-VA-BHG-DS-1     VA-BHG       2             1
fastp-VA-BHG-DS-2 fastp-VA-BHG-DS-2     VA-BHG       1             1
fastp-VA-BHG-DS-3 fastp-VA-BHG-DS-3     VA-BHG       1             1
fastp-VA-BHG-DS-4 fastp-VA-BHG-DS-4     VA-BHG       1             1
fastp-VA-BHG-DS-5 fastp-VA-BHG-DS-5     VA-BHG       1             1
fastp-WV-SR-P1-1   fastp-WV-SR-P1-1      WV-SR       1             1
fastp-WV-SR-P1-2   fastp-WV-SR-P1-2      WV-SR       1             1
fastp-WV-SR-P1-3   fastp-WV-SR-P1-3      WV-SR       1             1
fastp-WV-SR-P1-4   fastp-WV-SR-P1-4      WV-SR       1             1
fastp-WV-SR-P1-5   fastp-WV-SR-P1-5      WV-SR       1             1

## Week 11‐12: Phylogenomics, concatenation, and coalescent analysis
<img width="428" height="381" alt="image" src="https://github.com/user-attachments/assets/bb9cbc07-5e33-468d-a69f-a57b79e48a95" />
<img width="425" height="380" alt="image" src="https://github.com/user-attachments/assets/ad82831c-0929-4a19-a8b8-4b342a194f30" />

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
