# **Polarized NAD⁺–PARP, Methyl-Sink, and Residual PDE4–Glutathione Transcriptional Signatures in Atopic Dermatitis: A Multi-Cohort Meta-Analysis and Therapeutic Persistence Study**

## **1\. Abstract**

**Background.** Dupilumab reverses many inflammatory and epidermal abnormalities in atopic dermatitis (AD), but clinical improvement does not necessarily mean that diseased skin has returned to a healthy molecular state. We examined which metabolic and immune expression patterns tracked clinical severity and which remained abnormal during treatment.

**Methods.** We performed a secondary analysis of five public AD skin microarray datasets, with subject-level baseline deduplication, random-effects pooling, and curated and MSigDB-derived gene scores. We analyzed paired biopsies from the dupilumab week 16 and crisaborole day 15 trials. Residual expression at week 16 was assessed against the healthy-control 90th or 10th percentile, depending on the baseline direction.

**Results.** Four cohorts contributed to the reported baseline meta-analysis. Lesional skin showed higher ADP-ribosylation and NAMPT–PARP scores (Hedges’ g \= 1.33 and 1.30) and a lower NMNAT1/2 score (g \= −1.19). The NNMT-minus-HNMT score was elevated (g \= 0.81) and correlated with baseline and longitudinal SCORAD (Spearman ρ \= 0.445 and 0.496). Mast-cell and proximal FcεRI scores correlated with the Stratum six-gene score; the mast-cell score had the strongest correlation with change in SCORAD (ρ \= 0.623). Selected cystine–glutathione–5-LOX genes increased even though broader pathway scores did not. At week 16, the PDE4 score remained elevated (q \= 0.012), and abnormalities in PDE4C, PARP14, GCLM, NMNAT1, and HNMT persisted in subsets of treated participants. Crisaborole reduced the NAMPT–PARP and NNMT-minus-HNMT scores relative to vehicle (q \= 0.0004 and 0.0010).

**Conclusions.** Residual expression at week 16 identifies candidates for testing topical PDE4 add-on therapy and investigational PARP14 inhibition. These data do not establish abnormal metabolic flux, supplement-triggered flares, or add-on efficacy.

## **2\. Introduction**

### **The Clinical Problem**

Dupilumab inhibits interleukin-4 and interleukin-13 signaling through the shared IL-4 receptor α subunit. Biopsy studies show that treatment reduces type 2 inflammatory and epidermal hyperplasia signatures while restoring expression of several barrier and differentiation genes \[1,2\]. Despite these gains, some patients respond only partially, and disease can recur after treatment withdrawal. Clinical clearance also does not guarantee molecular resolution. Bangert et al \[3\] found that mature dendritic cells, TH2A cells, and Tc2 cells could persist in clinically resolved AD skin for up to a year during IL-4Rα blockade. Their findings establish a precedent for residual cutaneous abnormalities, but they do not establish which abnormalities predict future flares. The question here was whether expression patterns involving metabolism show a similar separation between clinical improvement and molecular resolution.

### **Metabolic-Immune Blind Spots in AD**

Three metabolic systems offer a starting point. The first is nicotinamide adenine dinucleotide (NAD⁺) metabolism. NAD⁺ synthesis, consumption, and transport are compartmentalized, so an increase in one pathway’s transcripts need not imply a larger NAD⁺ pool or greater supply to mitochondria \[4–6\]. PARP14 participates in STAT6-dependent transcription, whereas PARP9 and PARP14 have distinct roles in interferon-linked macrophage signaling \[7,8\]. Human inflammatory skin studies also implicate kynureninase, encoded by KYNU, providing a reason to examine the kynurenine pathway alongside NAD⁺ salvage and consumption \[9\].

The second system involves methyl-group use. Nicotinamide N-methyltransferase (NNMT) uses S-adenosylmethionine (SAM) to methylate nicotinamide and can act as a methyl sink in experimental systems. Histamine N-methyltransferase (HNMT) also uses SAM, but inactivates intracellular histamine \[10,11\]. The third system links cystine uptake and glutathione (GSH) synthesis to lipid mediators. SLC7A11 encodes the transport subunit of the xCT cystine–glutamate exchanger, and GCLC and GCLM contribute to GSH synthesis. In the leukotriene pathway, 5-lipoxygenase supplies the LTA₄ precursor that LTC₄ synthase conjugates with GSH \[12–15\]. These biochemical links motivate examining the genes together, but do not establish that the corresponding reactions are increased in AD skin.

### **Translational Rationale & Hypothesis Framing**

We asked whether these expression patterns track severity, align with a leukotriene-high, barrier-low transcriptional score, or remain abnormal after IL-4Rα or phosphodiesterase 4 (PDE4) inhibition. A related question concerns oral nicotinamide mononucleotide (NMN), an NAD⁺ precursor, and N-acetylcysteine (NAC), a cysteine donor. Could either supplement alter substrate availability in skin with an active or partly resolved inflammatory program? The biopsy datasets did not record supplement exposure or supplement-associated flares. The analysis therefore treats NMN and NAC as hypotheses for follow-up, not as explanations for observed clinical events. Likewise, the six-gene score was used as a transcriptional comparator, not as a validated predictor of flare risk.

### **Study Objectives**

Study 103CvD v3 had three objectives: to characterize four metabolic and immune expression patterns and their relation to AD severity; to quantify residual abnormalities at week 16 of dupilumab treatment; and to compare those findings with the transcriptional response to topical crisaborole in a separate randomized trial \[16\]. The cross-trial comparison was intended to identify candidate biomarkers and treatment combinations for prospective testing, not to rank the two drugs or estimate their combined effect.

## **3\. Methods**

### **Cohort Selection & Subject-Level Deduplication**

The pipeline retrieved Affymetrix GPL570 skin expression matrices and sample metadata from the Gene Expression Omnibus (GEO): GSE36842, GSE107361, GSE130588, GSE32924, and GSE133477 \[17–21\]. GSE130588 and GSE133477 supplied the dupilumab and crisaborole trial biopsies, respectively \[1,16\]. Tissue status, subject identifier, visit, treatment assignment, and clinical scores were parsed from GEO metadata. Probes were mapped to gene symbols using the GPL570 annotation. If several probes mapped to a gene, the pipeline retained the probe with the highest across-sample variance. It applied a log₂ transformation when the cohort’s expression distribution met the script’s scale criterion.

To avoid counting multiple baseline biopsies from the same person as independent observations, the pipeline retained the chronic lesion when both acute and chronic lesions were available in GSE36842 and averaged paired day 1 target-lesion scores within participants in GSE133477. Other repeated baseline scores were averaged by subject where applicable. The planned analyses distinguished healthy-control references from nonlesional AD skin, the latter used for GSE133477. The code preferred healthy controls when at least three were identified and otherwise used nonlesional samples. The supplied master summary labels its pooled table “ALL k=5,” but reports four contributing estimates for every module and does not identify them \[22\]. The pooled results are therefore reported as four-cohort estimates, without assuming that all four pooled contrasts used healthy controls.

### **Module Curation & Standardized MSigDB Gene Sets**

To avoid averaging genes with opposing expression patterns into a single NAD⁺ score, we separated CUR\_NAMPT\_PARP\_Effector (NAMPT, PARP1, PARP9, PARP14, and AIFM1) from CUR\_NMNAT\_Homeostatic (NMNAT1 and NMNAT2). Other scores covered CD38-linked methyl metabolism, kynurenine metabolism, proximal and shared FcεRI signaling, the GSH core, four PDE4 isoforms, and exploratory prostaglandin, sulfur-sensing, and leukotriene pathways. CUR\_NNMT\_minus\_HNMT\_Sink was calculated by subtracting the HNMT z score from the NNMT z score. It is a difference of standardized transcript measurements, not an expression ratio or a measure of methylation flux.

The analysis included eight Gene Ontology Biological Process or KEGG sets obtained through MSigDB when available \[23\]. These covered protein ADP-ribosylation, mast-cell activation, nicotinate and nicotinamide metabolism, NAD⁺ biosynthesis, glutathione metabolism, leukotriene biosynthesis, arachidonic acid metabolism, and histamine metabolism. The script used embedded fallback sets if retrieval failed; the master summary does not identify which gene-list version was used for each score. Gene expression was standardized to the cohort reference with a standard-deviation floor of 0.15 and z scores clipped at ±12. Module scores averaged the available genes, with at least two required. The Stratum score used cohort-wide standardized expression with weights of 1.11 for ALOX5, 0.87 for CYSLTR1, 0.41 for PDE4C, 0.23 for PDE4B, −0.36 for FLG, and −1.17 for LOR. The script required at least four of the six genes to calculate that score.

### **Cross-Cohort Random-Effects Meta-Analysis**

Baseline lesion–reference differences were summarized as small-sample-corrected Hedges’ g and pooled with DerSimonian–Laird random effects \[24,25\]. The pipeline reported 95% confidence intervals, I², and Benjamini–Hochberg q values within the groups labeled PRIMARY and EXPLORATORY \[26\]. Within cohorts, Spearman correlations linked each module to the Stratum score and, when sufficient clinical data were available, to baseline Scoring Atopic Dermatitis (SCORAD). Correlations were pooled after Fisher z transformation. The script applied false discovery rate correction to the Stratum correlations but not to baseline SCORAD or longitudinal clinical correlations.

### **Paired Trial DiD, Residual Persistence & Longitudinal Coupling**

For dupilumab versus placebo, ordinary least squares ANCOVA modeled week 16 expression as a function of treatment arm and baseline expression. The 28 participants with paired biopsies comprised 17 receiving dupilumab and 11 receiving placebo. The pipeline labels the estimate “DiD”; for this trial it is a baseline-adjusted post-treatment contrast, not a simple difference of changes. The crisaborole trial did yield a within-person difference-in-differences contrast: the day 1 to day 15 change in the vehicle-treated lesion was subtracted from the corresponding change in the crisaborole-treated lesion, and the contrasts were tested with the Wilcoxon signed-rank test. The supplied summary reports 39 complete active-lesion trajectories and 37 complete vehicle-lesion trajectories. The exact intersection used in the paired test is recorded in the trial CSV, not in the supplied summary.

Residual expression was assessed among the 17 evaluable dupilumab-treated participants. A value counted toward persistence if it exceeded the healthy-control 90th percentile for a feature classified as higher at baseline, or fell below the 10th percentile for one classified as lower. A separate Mann–Whitney test compared the week 16 and healthy-control distributions, with false discovery rate correction by module family. The percentile count and the group comparison answer different questions. Changes in module scores were correlated with changes in SCORAD and the Eczema Area and Severity Index (EASI) across both trial arms.

### **Driver-Gene Decomposition & Verification**

The pipeline targeted 29 individual genes and reported results for 28 in GSE130588 and 26 in GSE133477. The baseline gene statistic was a difference in median standardized expression, not a log₂ fold change. Driver-gene treatment p values were nominal. The script also included five synthetic pre-flight checks covering subject deduplication, Hedges’ g and DerSimonian–Laird pooling, Fisher z pooling, recovery of a known ANCOVA effect, and classification against the 90th-percentile threshold. These checks test computational behavior on known inputs; they do not independently validate the sample annotations or reproduce the biological results.

## **4\. Results**

### **4.1 Cross-Cohort Meta-Analysis Defines a Four-Axis Lesional Architecture**

**Axis 1: NAD⁺ bifurcation.** The strongest and most consistent positive difference was for GOBP\_ADP\_Ribosylation (g \= 1.33, 95% CI \[1.04, 1.61\], I² \= 0%, q \= 1.53 × 10⁻¹⁸) (Table 1). CUR\_NAMPT\_PARP\_Effector was also elevated (g \= 1.30, q \= 0.0017), whereas CUR\_NMNAT\_Homeostatic was lower (g \= −1.19, q \= 0.0017). Both curated effects showed substantial heterogeneity (I² \= 82.9% and 80.9%, respectively). In GSE130588, NAMPT, PARP1, PARP9, and PARP14 had positive baseline expression differences, while NMNAT1 and NMNAT2 had differences of −1.45 and −1.81 standardized units. The pooled kynurenine score was higher (g \= 0.72, q \= 0.0224), and KYNU differed by \+1.41 and \+2.37 units in the two trial cohorts. The kynurenine module itself was lower at baseline in GSE130588, illustrating why the pooled score should not be interpreted as uniform pathway activation.

**Axis 2: NNMT–HNMT contrast.** The NNMT-minus-HNMT score was elevated (g \= 0.81, I² \= 46.3%, q \= 0.0002). NNMT was higher at baseline in GSE130588 and GSE133477 (+0.86 and \+0.59 standardized units). HNMT was lower in both, but the difference was larger in GSE130588 (−1.38 versus −0.14). The broader CD38–NNMT methylation module did not show a statistically significant pooled baseline difference.

**Axis 3: Mast-cell and FcεRI scores versus other bulk signals.** The mast-cell activation and proximal FcεRI scores were higher in lesions (g \= 0.87, q \= 0.0400; and g \= 0.69, q \= 0.0155). In contrast, CUR\_HCAR2\_PGD2\_Bypass and CUR\_H2S\_TRPA1\_MastFlare were lower (g \= −1.35, q \= 0.0041; and g \= −1.05, q \= 7.44 × 10⁻⁵). HPGDS and TPSAB1 were also lower in GSE130588, by 3.47 and 1.73 standardized units. Thus, the positive mast-cell score did not extend to every mast-cell-associated transcript or mediator pathway.

**Axis 4: Selected cystine–GSH–5-LOX genes versus composite scores.** The pooled GSH core score was near zero; KEGG glutathione metabolism and GO leukotriene biosynthesis had negative estimates but did not pass their false discovery rate thresholds. Individual genes showed a different pattern. SLC7A11 was higher in both trial cohorts (+0.86 and \+1.29). GCLM (+1.75) and ALOX5 (+1.02) were higher in GSE130588, and GCLC was higher in GSE133477 (+1.76). In GSE130588, GSR and LTC4S were lower (−1.37 and −1.25). These are gene-level directions and magnitudes, not individually adjusted significance findings. “Focal” here refers to selected genes, not a spatially localized cell population demonstrated by the data.

**Table 1\. Random-effects meta-analysis of baseline lesional versus reference skin**

| Module | Family | Hedges’ g | 95% CI | I², % | q |
| :---- | :---- | :---- | :---- | :---- | :---- |
| CUR\_NAMPT\_PARP\_Effector | Primary | 1.30 | 0.57 to 2.03 | 82.9 | 0.0017 |
| CUR\_NMNAT\_Homeostatic | Primary | −1.19 | −1.87 to −0.52 | 80.9 | 0.0017 |
| CUR\_CD38\_NNMT\_MethylSink | Primary | 0.40 | −0.29 to 1.09 | 83.6 | 0.2759 |
| LINCS\_NAD\_DeNovo\_Kynurenine | Primary | 0.72 | 0.16 to 1.27 | 73.6 | 0.0224 |
| LINCS\_FcEpsilonRI\_Proximal | Primary | 0.69 | 0.19 to 1.19 | 67.8 | 0.0155 |
| LINCS\_FcEpsilonRI\_Shared | Primary | 0.80 | 0.02 to 1.57 | 86.1 | 0.0639 |
| LINCS\_Prespecified\_GSH\_Core | Primary | −0.06 | −1.17 to 1.04 | 93.4 | 0.9108 |
| STRATUM\_PDE4\_Axis | Primary | 0.63 | 0.01 to 1.26 | 79.9 | 0.0639 |
| CUR\_NNMT\_minus\_HNMT\_Sink | Primary | 0.81 | 0.43 to 1.20 | 46.3 | 0.0002 |
| GOBP\_ADP\_Ribosylation | Primary | 1.33 | 1.04 to 1.61 | 0.0 | 1.53 × 10⁻¹⁸ |
| GOBP\_Mast\_Cell\_Activation | Primary | 0.87 | 0.12 to 1.62 | 84.9 | 0.0400 |
| KEGG\_Nicotinate\_NAD | Primary | −0.50 | −1.26 to 0.26 | 86.4 | 0.2396 |
| CUR\_HCAR2\_PGD2\_Bypass | Exploratory | −1.35 | −2.15 to −0.54 | 85.9 | 0.0041 |
| CUR\_GSH\_LTC4S\_Flux | Exploratory | 0.32 | −0.45 to 1.09 | 87.0 | 0.4784 |
| CUR\_H2S\_TRPA1\_MastFlare | Exploratory | −1.05 | −1.51 to −0.59 | 60.8 | 7.44 × 10⁻⁵ |
| GOBP\_NAD\_Biosynthesis | Exploratory | 0.37 | −0.07 to 0.80 | 59.9 | 0.1325 |
| KEGG\_Glutathione\_Metab | Exploratory | −1.06 | −2.20 to 0.08 | 93.2 | 0.1110 |
| GOBP\_Leukotriene\_Biosynth | Exploratory | −0.96 | −1.90 to −0.03 | 90.4 | 0.0872 |
| KEGG\_Arachidonic\_Acid | Exploratory | −1.12 | −1.89 to −0.35 | 85.3 | 0.0111 |
| GOBP\_Histamine\_Metab | Exploratory | −0.02 | −0.73 to 0.70 | 85.0 | 0.9612 |

*Four cohorts contributed to each estimate. Positive g indicates a higher lesional score. q values were adjusted within module families. Source: master summary \[22\].*

### **4.2 Endotype Coupling and Longitudinal Clinical Severity Tracking**

The two strongest correlates of the Stratum score were proximal FcεRI (ρ \= 0.655, I² \= 55.1%, q \= 2.03 × 10⁻⁷) and mast-cell activation (ρ \= 0.632, I² \= 0%, q \= 7.62 × 10⁻¹⁶) (Table 2). The PDE4 axis, ADP-ribosylation, and NAMPT–PARP scores also correlated with Stratum (ρ \= 0.528, 0.430, and 0.415, respectively; I² \= 0% for all three). Some of these associations are partly built into the score definitions: the proximal FcεRI module shares ALOX5 with Stratum, and the PDE4 module shares PDE4B and PDE4C. No corresponding claim of independent validation is made.

**Table 2\. Pooled baseline correlations with the Stratum six-gene score and SCORAD**

| Module | Stratum ρ | Stratum I², % | Stratum q | SCORAD ρ | SCORAD p |
| :---- | :---- | :---- | :---- | :---- | :---- |
| CUR\_NAMPT\_PARP\_Effector | 0.415 | 0.0 | 1.73 × 10⁻⁶ | 0.402 | 0.0019 |
| CUR\_NMNAT\_Homeostatic | −0.173 | 61.5 | 0.3142 | −0.082 | 0.5515 |
| CUR\_CD38\_NNMT\_MethylSink | 0.258 | 0.0 | 0.0052 | 0.276 | 0.0395 |
| LINCS\_NAD\_DeNovo\_Kynurenine | 0.623 | 84.6 | 0.0052 | 0.362 | 0.0057 |
| LINCS\_FcEpsilonRI\_Proximal | 0.655 | 55.1 | 2.03 × 10⁻⁷ | 0.247 | 0.0664 |
| LINCS\_FcEpsilonRI\_Shared | 0.166 | 37.4 | 0.2145 | 0.303 | 0.0230 |
| LINCS\_Prespecified\_GSH\_Core | 0.025 | 40.1 | 0.8857 | 0.229 | 0.0897 |
| STRATUM\_PDE4\_Axis | 0.528 | 0.0 | 2.67 × 10⁻¹⁰ | −0.221 | 0.7285 |
| CUR\_NNMT\_minus\_HNMT\_Sink | 0.258 | 72.8 | 0.2145 | 0.445 | 0.0005 |
| GOBP\_ADP\_Ribosylation | 0.430 | 0.0 | 7.07 × 10⁻⁷ | 0.294 | 0.0272 |
| GOBP\_Mast\_Cell\_Activation | 0.632 | 0.0 | 7.62 × 10⁻¹⁶ | 0.392 | 0.0026 |
| KEGG\_Nicotinate\_NAD | −0.025 | 69.0 | 0.8857 | 0.239 | 0.0760 |
| CUR\_HCAR2\_PGD2\_Bypass | −0.232 | 0.0 | 0.1171 | 0.244 | 0.4346 |
| CUR\_GSH\_LTC4S\_Flux | 0.236 | 0.0 | 0.0554 | −0.033 | 0.9327 |
| CUR\_H2S\_TRPA1\_MastFlare | −0.199 | 56.6 | 0.2773 | −0.239 | 0.0756 |
| GOBP\_NAD\_Biosynthesis | 0.230 | 74.0 | 0.2917 | 0.326 | 0.0139 |
| KEGG\_Glutathione\_Metab | −0.066 | 0.0 | 0.5212 | 0.407 | 0.2656 |
| GOBP\_Leukotriene\_Biosynth | 0.121 | 0.0 | 0.2773 | 0.167 | 0.2209 |
| KEGG\_Arachidonic\_Acid | −0.130 | 0.0 | 0.2773 | 0.046 | 0.7402 |
| GOBP\_Histamine\_Metab | 0.008 | 0.0 | 0.9276 | −0.046 | 0.8477 |

*Stratum correlations were pooled across four cohorts and baseline SCORAD correlations across two. Stratum q values were adjusted within module families; SCORAD p values are nominal. Source: master summary \[22\].*

The NNMT-minus-HNMT score had the largest pooled positive association with baseline SCORAD among the tested modules (ρ \= 0.445, nominal p \= 0.0005; two cohorts) (Table 2). Among the 28 paired GSE130588 participants, changes in mast-cell activation had the strongest association with changes in SCORAD (ρ \= 0.623, p \= 0.0004) and also tracked EASI (ρ \= 0.436, p \= 0.0205) (Table 3). Changes in SCORAD correlated with changes in the NNMT-minus-HNMT, proximal FcεRI, PDE4, and NAMPT–PARP scores (ρ \= 0.496, 0.418, 0.398, and 0.386; nominal p \= 0.0073, 0.0270, 0.0360, and 0.0422). The NAMPT–PARP score also tracked change in EASI (ρ \= 0.447, p \= 0.0170). The GSH and leukotriene modules showed no statistically detectable association with clinical scores in the reported analyses. These correlations pooled both treatment arms and do not show that changes in a module mediated clinical improvement.

**Table 3\. Correlations of week 16 changes in module scores with changes in clinical severity in GSE130588**

| Module | ΔSCORAD ρ | ΔSCORAD p | ΔEASI ρ | ΔEASI p |
| :---- | :---- | :---- | :---- | :---- |
| CUR\_NAMPT\_PARP\_Effector | 0.386 | 0.0422 | 0.447 | 0.0170 |
| CUR\_NMNAT\_Homeostatic | −0.217 | 0.2679 | −0.115 | 0.5603 |
| CUR\_CD38\_NNMT\_MethylSink | 0.311 | 0.1073 | 0.290 | 0.1335 |
| LINCS\_NAD\_DeNovo\_Kynurenine | 0.365 | 0.0565 | 0.236 | 0.2268 |
| LINCS\_FcEpsilonRI\_Proximal | 0.418 | 0.0270 | 0.176 | 0.3696 |
| LINCS\_FcEpsilonRI\_Shared | 0.018 | 0.9295 | 0.047 | 0.8120 |
| LINCS\_Prespecified\_GSH\_Core | −0.058 | 0.7693 | −0.158 | 0.4237 |
| STRATUM\_PDE4\_Axis | 0.398 | 0.0360 | 0.349 | 0.0690 |
| CUR\_NNMT\_minus\_HNMT\_Sink | 0.496 | 0.0073 | 0.336 | 0.0804 |
| GOBP\_ADP\_Ribosylation | 0.315 | 0.1022 | 0.341 | 0.0758 |
| GOBP\_Mast\_Cell\_Activation | 0.623 | 0.0004 | 0.436 | 0.0205 |
| KEGG\_Nicotinate\_NAD | 0.342 | 0.0753 | 0.288 | 0.1366 |
| CUR\_HCAR2\_PGD2\_Bypass | −0.070 | 0.7231 | −0.060 | 0.7630 |
| CUR\_GSH\_LTC4S\_Flux | −0.082 | 0.6799 | −0.240 | 0.2192 |
| CUR\_H2S\_TRPA1\_MastFlare | −0.097 | 0.6238 | −0.325 | 0.0920 |
| GOBP\_NAD\_Biosynthesis | 0.356 | 0.0632 | 0.218 | 0.2654 |
| KEGG\_Glutathione\_Metab | −0.044 | 0.8227 | −0.093 | 0.6377 |
| GOBP\_Leukotriene\_Biosynth | 0.213 | 0.2754 | 0.099 | 0.6179 |
| KEGG\_Arachidonic\_Acid | −0.074 | 0.7086 | −0.103 | 0.6004 |
| GOBP\_Histamine\_Metab | −0.025 | 0.8988 | −0.187 | 0.3416 |

*Each Spearman correlation used 28 participants across both trial arms. p values are nominal, and the correlations were not adjusted for treatment arm. Source: master summary \[22\].*

### **4.3 Dupilumab Week 16 Normalization vs. Residual Transcriptional Persistence**

The baseline-adjusted dupilumab–placebo estimates were negative for NNMT-minus-HNMT (−1.16, p \= 0.0252), CD38–NNMT (−0.75, p \= 0.0199), the PDE4 axis (−0.41, p \= 0.0260), and mast-cell activation (−0.39, p \= 0.0170). All four had q \= 0.0780 and therefore did not meet a 5% false discovery rate threshold (Table 4). At the gene level, the decreases in NNMT, PARP9, and KYNU had nominal p values of 0.0450, 0.0072, and 0.0077, respectively. At week 16, none of the 17 treated participants exceeded the directional threshold for NNMT. One of 17 exceeded it for NAMPT, two for KYNU, one for mast-cell activation, and five for PARP9. These percentages do not establish equivalence to healthy skin. In particular, the mast-cell score was significantly *lower* than the healthy-control distribution at week 16 (q \= 0.0032), despite having few values above the upper threshold.

**Table 4\. Module-level treatment contrasts in the dupilumab and crisaborole trials**

| Module | Dupilumab estimate | p | q | Crisaborole estimate | p | q |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| CUR\_NAMPT\_PARP\_Effector | −0.359 | 0.1759 | 0.3518 | −0.798 | 3.13 × 10⁻⁵ | 0.0004 |
| CUR\_NMNAT\_Homeostatic | 0.156 | 0.4963 | 0.6001 | 0.369 | 0.1718 | 0.2577 |
| CUR\_CD38\_NNMT\_MethylSink | −0.745 | 0.0199 | 0.0780 | −0.540 | 0.0152 | 0.0608 |
| LINCS\_NAD\_DeNovo\_Kynurenine | −0.912 | 0.0978 | 0.2348 | −0.276 | 0.0490 | 0.0981 |
| LINCS\_FcEpsilonRI\_Proximal | −0.166 | 0.2647 | 0.4236 | 0.093 | 0.9881 | 0.9881 |
| LINCS\_FcEpsilonRI\_Shared | −0.013 | 0.9290 | 0.9290 | −0.306 | 0.0336 | 0.0981 |
| LINCS\_Prespecified\_GSH\_Core | −0.152 | 0.2824 | 0.4236 | −0.017 | 0.7204 | 0.7859 |
| STRATUM\_PDE4\_Axis | −0.412 | 0.0260 | 0.0780 | −0.194 | 0.2743 | 0.3657 |
| CUR\_NNMT\_minus\_HNMT\_Sink | −1.163 | 0.0252 | 0.0780 | −0.994 | 0.0002 | 0.0010 |
| GOBP\_ADP\_Ribosylation | −0.059 | 0.5736 | 0.6258 | −0.125 | 0.1491 | 0.2555 |
| GOBP\_Mast\_Cell\_Activation | −0.393 | 0.0170 | 0.0780 | −0.160 | 0.0423 | 0.0981 |
| KEGG\_Nicotinate\_NAD | −0.106 | 0.5001 | 0.6001 | 0.004 | 0.3160 | 0.3793 |
| CUR\_HCAR2\_PGD2\_Bypass | 0.246 | 0.2994 | 0.9451 | 0.134 | 0.2486 | 0.4972 |
| CUR\_GSH\_LTC4S\_Flux | −0.024 | 0.8466 | 0.9451 | −0.002 | 0.9643 | 0.9762 |
| CUR\_H2S\_TRPA1\_MastFlare | 0.033 | 0.7461 | 0.9451 | 0.439 | 0.0023 | 0.0181 |
| GOBP\_NAD\_Biosynthesis | −0.490 | 0.1253 | 0.9451 | −0.185 | 0.0349 | 0.1396 |
| KEGG\_Glutathione\_Metab | 0.032 | 0.8007 | 0.9451 | 0.022 | 0.6545 | 0.9606 |
| GOBP\_Leukotriene\_Biosynth | −0.015 | 0.9220 | 0.9451 | −0.043 | 0.7204 | 0.9606 |
| KEGG\_Arachidonic\_Acid | 0.024 | 0.8421 | 0.9451 | −0.014 | 0.9762 | 0.9762 |
| GOBP\_Histamine\_Metab | −0.006 | 0.9451 | 0.9451 | −0.192 | 0.0800 | 0.2134 |

*Dupilumab estimates are baseline-adjusted week 16 contrasts versus placebo (17 vs 11 participants). Crisaborole estimates are median within-person differences in day 1 to day 15 change versus vehicle. The summary reports 39 active-lesion and 37 vehicle-lesion trajectories, but not the number with both. The columns do not estimate a head-to-head treatment effect. Source: master summary \[22\].*

The PDE4 axis was the only module classified as higher at baseline in GSE130588 that also remained significantly higher than healthy controls at week 16\. Its median difference was \+0.57 score units (q \= 0.0120), with 7 of 17 participants (41.2%) above the healthy 90th percentile (Table 5). All 17 exceeded that threshold for PDE4C; its adjusted treatment contrast was −0.09 (p \= 0.6971). PARP14 remained above threshold in 11 of 17 (64.7%; contrast −0.38, p \= 0.4937), GCLM in 17 of 17, and SLC7A11 in 6 of 17 (35.3%). None of these genes showed a statistically detectable reduction relative to placebo.

The NMNAT module remained below the healthy 10th percentile in 14 of 17 participants (82.4%; group comparison q \= 8.44 × 10⁻⁵). NMNAT1 and HNMT were each below their respective thresholds in 11 of 17 (64.7%). Several broad glutathione, leukotriene, and arachidonic acid scores also remained low. The residual pattern therefore comprised both elevated and suppressed features. It describes the evaluable treated group, not a subgroup defined by clinical response.

**Table 5\. Residual module expression after 16 weeks of dupilumab versus healthy controls**

| Module | Baseline direction | Week 16 median difference | Beyond directional threshold, n/17 (%) | Group comparison q |
| :---- | :---- | :---- | :---- | :---- |
| KEGG\_Arachidonic\_Acid | Lower | −0.993 | 16/17 (94.1) | 5.01 × 10⁻⁶ |
| KEGG\_Glutathione\_Metab | Lower | −0.917 | 16/17 (94.1) | 5.73 × 10⁻⁶ |
| GOBP\_Leukotriene\_Biosynth | Lower | −1.253 | 15/17 (88.2) | 5.73 × 10⁻⁶ |
| CUR\_NMNAT\_Homeostatic | Lower | −1.305 | 14/17 (82.4) | 8.44 × 10⁻⁵ |
| CUR\_CD38\_NNMT\_MethylSink | Lower | −1.230 | 14/17 (82.4) | 0.0001 |
| LINCS\_NAD\_DeNovo\_Kynurenine | Lower | −1.331 | 13/17 (76.5) | 0.0008 |
| KEGG\_Nicotinate\_NAD | Lower | −0.751 | 13/17 (76.5) | 8.44 × 10⁻⁵ |
| GOBP\_NAD\_Biosynthesis | Lower | −1.210 | 12/17 (70.6) | 0.0005 |
| CUR\_HCAR2\_PGD2\_Bypass | Lower | −1.081 | 11/17 (64.7) | 4.25 × 10⁻⁵ |
| LINCS\_Prespecified\_GSH\_Core | Lower | −0.405 | 11/17 (64.7) | 0.0009 |
| CUR\_H2S\_TRPA1\_MastFlare | Lower | −0.406 | 10/17 (58.8) | 0.0003 |
| STRATUM\_PDE4\_Axis | Higher | \+0.572 | 7/17 (41.2) | 0.0120 |
| LINCS\_FcEpsilonRI\_Proximal | Higher | −0.126 | 5/17 (29.4) | 0.9151 |
| GOBP\_Histamine\_Metab | Lower | −0.378 | 5/17 (29.4) | 0.0007 |
| CUR\_GSH\_LTC4S\_Flux | Lower | −0.089 | 5/17 (29.4) | 0.1238 |
| GOBP\_ADP\_Ribosylation | Higher | \+0.164 | 4/17 (23.5) | 0.1970 |
| CUR\_NAMPT\_PARP\_Effector | Higher | −0.086 | 3/17 (17.6) | 0.9151 |
| LINCS\_FcEpsilonRI\_Shared | Lower | −0.351 | 3/17 (17.6) | 0.1276 |
| CUR\_NNMT\_minus\_HNMT\_Sink | Higher | \+0.215 | 2/17 (11.8) | 0.5687 |
| GOBP\_Mast\_Cell\_Activation | Higher | −0.549 | 1/17 (5.9) | 0.0032 |

*The directional threshold was the healthy-control 90th percentile for modules classified as higher at baseline and the 10th percentile for those classified as lower. The q values apply to the Mann–Whitney group comparisons, not to the threshold counts. Source: master summary \[22\].*

### **4.4 Crisaborole Day 15 Split-Body Response Highlights Mechanistic Complementarity**

Relative to vehicle, crisaborole reduced CUR\_NAMPT\_PARP\_Effector (median paired difference-in-differences \= −0.80, q \= 0.0004) and CUR\_NNMT\_minus\_HNMT\_Sink (−0.99, q \= 0.0010). The exploratory H₂S–TRPA1 module increased (+0.44, q \= 0.0181). The broader ADP-ribosylation and PDE4 scores did not show adjusted-significant changes, so the crisaborole response was not uniform across related modules (Table 4).

The gene-level contrasts were negative, at nominal significance, for NAMPT (−1.73, p \= 0.0159), PARP1 (−0.58, p \= 0.0189), PARP9 (−0.45, p \= 0.0065), PARP14 (−0.46, p \= 0.0159), KYNU (−0.98, p \= 0.0062), and NNMT (−0.85, p \= 0.0041). PDE4B (−0.54, p \= 0.0298) and PDE4D (−0.90, p \= 0.0323) also decreased, while GSR increased (+0.49, p \= 0.0233). Neither trial detected a statistically significant treatment-associated change in PDE4C, SLC7A11, GCLC, GCLM, ALOX5, or HNMT (Table 6). This is not evidence of complete resistance. The crisaborole cohort also lacked the healthy reference needed to determine whether day 15 expression returned to healthy levels.

**Table 6\. Gene-level baseline differences, treatment contrasts, and week 16 residual expression**

| Gene | Dupilumab cohort baseline Δz | Dupilumab contrast | p | Week 16 beyond threshold, n/17 | Crisaborole cohort baseline Δz | Crisaborole contrast | p |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| NAMPT | \+0.874 | −0.379 | 0.2539 | 1/17 | \+2.323 | −1.734 | 0.0159 |
| NMNAT1 | −1.448 | −0.208 | 0.4417 | 11/17 | −0.342 | −0.093 | 0.8580 |
| NMNAT2 | −1.806 | \+0.441 | 0.2052 | 7/17 | −1.776 | \+0.608 | 0.0653 |
| PARP1 | \+0.643 | \+0.017 | 0.9816 | 3/17 | \+0.977 | −0.583 | 0.0189 |
| PARP9 | \+1.330 | −1.047 | 0.0072 | 5/17 | \+1.374 | −0.453 | 0.0065 |
| PARP14 | \+2.045 | −0.378 | 0.4937 | 11/17 | \+1.602 | −0.457 | 0.0159 |
| IDO1 | −0.952 | −1.474 | 0.4252 | 12/17 | −0.207 | −0.133 | 0.0082 |
| KYNU | \+1.413 | −1.089 | 0.0077 | 2/17 | \+2.366 | −0.983 | 0.0062 |
| CD38 | −0.392 | −1.278 | 0.1653 | 17/17 | — | — | — |
| NNMT | \+0.855 | −1.010 | 0.0450 | 0/17 | \+0.587 | −0.853 | 0.0041 |
| HNMT | −1.380 | \+0.035 | 0.8766 | 11/17 | −0.138 | \+0.197 | 0.3308 |
| AHCY | −2.161 | −0.309 | 0.2801 | 17/17 | \+1.630 | −0.353 | 0.1866 |
| MAT2A | \+0.428 | −0.340 | 0.3309 | 0/17 | \+0.776 | −0.657 | 0.0423 |
| SLC7A11 | \+0.863 | \+0.189 | 0.7008 | 6/17 | \+1.293 | −0.064 | 0.8933 |
| GCLC | −0.195 | −0.555 | 0.4758 | 2/17 | \+1.755 | −0.073 | 0.9762 |
| GCLM | \+1.748 | −0.090 | 0.7317 | 17/17 | \+0.269 | −0.361 | 0.1917 |
| GSR | −1.368 | \+0.458 | 0.1252 | 10/17 | −0.220 | \+0.489 | 0.0233 |
| ALOX5 | \+1.021 | −0.244 | 0.3494 | 2/17 | \+0.426 | \+0.487 | 0.7770 |
| ALOX5AP | −1.454 | −0.280 | 0.1751 | 9/17 | \+1.445 | −0.427 | 0.1105 |
| LTC4S | −1.253 | −0.054 | 0.5461 | 15/17 | — | — | — |
| PDE4B | \+0.574 | −0.004 | 0.9932 | 5/17 | \+0.833 | −0.540 | 0.0298 |
| PDE4C | \+2.977 | −0.086 | 0.6971 | 17/17 | −0.147 | \+0.557 | 0.1815 |
| PDE4D | −0.182 | −0.953 | 0.0591 | 3/17 | \+0.318 | −0.897 | 0.0323 |
| FCER1A | −0.338 | \+0.496 | 0.3047 | 6/17 | −0.064 | −0.078 | 0.7204 |
| SYK | \+1.342 | −0.300 | 0.2731 | 6/17 | \+0.676 | \+0.005 | 0.9287 |
| HPGDS | −3.469 | \+0.699 | 0.2535 | 15/17 | −1.257 | \+0.265 | 0.1718 |
| TPSAB1 | −1.729 | −0.619 | 0.1352 | 9/17 | \+0.075 | \+0.349 | 0.4461 |
| HDC | \+0.541 | −0.200 | 0.3926 | 0/17 | −0.054 | \+0.207 | 0.7204 |

*Baseline Δz is the difference in median standardized expression between lesions and the cohort reference, not a log₂ fold change. Trial contrasts are defined in Table 4; gene-level p values are nominal. Dupilumab threshold counts use the upper or lower healthy-control percentile according to baseline direction. A dash indicates a result not reported in the summary. Source: master summary \[22\].*

## **5\. Discussion**

### **5.1 Tackling Current Clinical Hurdles: From Residual Transcripts to Rational Add-On Therapy**

The clearest upward residual signal in the dupilumab analysis was the PDE4 axis. PDE4C was above the healthy threshold in all 17 evaluable treated participants, while the composite score was above threshold in seven. Concurrent abnormalities in PARP14, GCLM, NMNAT1, and HNMT broaden the list of candidate markers. This is a transcriptional parallel to the immune populations found in clinically resolved skin by Bangert et al \[3\], but the two findings are not interchangeable. Our analysis did not establish that the residual transcripts came from those populations or that they mark sites likely to flare.

Topical PDE4 inhibition is the most readily testable add-on hypothesis. Crisaborole is supported by a randomized biopsy study and the American Academy of Dermatology’s topical guideline \[16,27\]; roflumilast was evaluated in the phase 3 INTEGUMENT trials \[28,29\]. In the present reanalysis, crisaborole reduced the NAMPT–PARP score and lowered PARP14, NAMPT, PDE4B, and PDE4D expression at nominal significance. A trial could ask whether adding a topical PDE4 inhibitor to stable dupilumab treatment improves localized residual plaques or reduces subsequent flares. The change in PARP14 RNA is consistent with a downstream treatment effect, not direct PARP14 inhibition. Neither the PDE4C result nor a lower transcript score can be used to infer local cAMP turnover or to predict benefit from an add-on.

Persistent PARP14 elevation also provides a rationale for studying catalytic PARP14 inhibition. RBN-3143 has undergone first-in-human testing in healthy volunteers \[30\], which does not establish efficacy in AD. Moreover, genetic deletion of Parp14 worsened disease in a STAT6-driven mouse skin model \[31\]. Genetic deletion removes functions that catalytic inhibition may preserve. The direction of a therapeutic effect therefore cannot be inferred from PARP14 RNA alone.

Finally, the cystine–GSH expression findings do not support routine leukotriene blockade. Evidence for leukotriene receptor antagonists in unselected eczema is limited and does not establish consistent benefit \[32\]. Montelukast blocks the CysLT₁ receptor; it does not inhibit 5-LOX or turn off the SLC7A11–GCLM program. Any future trial should prespecify a biomarker subgroup and verify that the biomarker relates to leukotriene production or signaling before treating it as a predictor of response.

### **5.2 Mechanistic Insights & Evidentiary Boundaries Across the Four Axes**

The NAD⁺ results show expression moving in opposite directions: higher NAMPT, PARP, and KYNU signals alongside lower NMNAT1/2. They do not show a futile cycle or tell us whether lesional NAD⁺ is high or low. Luongo et al \[5\] showed that mammalian mitochondria can import intact NAD⁺ through SLC25A51. Loss of the transporter reduced mitochondrial but not whole-cell NAD⁺ and impaired respiration; in isolated mitochondria, intact NAD⁺, rather than NMN or nicotinamide, increased the measured mitochondrial pool under the tested conditions. Lower NMNAT1/2 RNA is therefore not proof of mitochondrial NAD⁺ depletion, nor is it evidence that exogenous NMN is preferentially diverted into inflammatory signaling. PARP9 and PARP14 should also not be counted as equivalent catalytic sinks: their roles in STAT1 signaling differ, and PARP9 can function in a complex with DTX3L \[7,33\].

The NNMT-minus-HNMT score is compatible with altered methyl-group use and histamine handling. Whether NNMT competes with HNMT for SAM in AD skin depends on enzyme activity, substrate availability, and whether the enzymes access the same intracellular pool. The biopsies measured none of these. They also did not measure histamine half-life or barrier methylation. Nonhistaminergic pathways are important in AD itch, and oral H₁ antihistamines have not shown consistent add-on benefit in eczema \[34,35\].

The mast-cell and FcεRI scores cannot distinguish a change in cell numbers from a change in signaling within those cells. Epidermal hyperplasia and changes in the relative contribution of dermal cells are plausible explanations for some bulk-biopsy differences, but were not tested here \[1,36,37\]. HCAR2 mediates nicotinic acid flushing, with contributions from keratinocytes and immune cells, but those studies do not show that NMN activates HCAR2 \[38,39\]. Experimental H₂S–TRPA1 nociception likewise does not establish a human AD flare mechanism \[40\]. A low bulk score neither proves dermal dilution nor excludes focal or inducible mediator release.

NAC can supply cysteine without relying on xCT-mediated cystine uptake \[41\]. That makes substrate availability a testable question, but the expression results do not show that NAC increases reduced GSH or LTC₄ in lesional skin. Given the lower bulk LTC4S signal, a focal increase in leukotriene production would require direct evidence of enzyme activity and product formation in the relevant cells.

### **5.3 Hypothesis-Generating Implications for Oral NMN and NAC Supplementation**

The expression patterns suggest specific measurements for a supplement study. For NMN, the question is whether exposure changes lesional NAD⁺ turnover, ADP-ribosylation, or nicotinamide methylation in skin with high PARP14 or an altered NNMT–HNMT balance. For NAC, the question is whether cysteine delivery changes GSH or leukotriene production in cells expressing GCLM, SLC7A11, and ALOX5. The present study did not measure any of these responses and cannot determine whether either supplement, alone or together, precipitates eczema flares.

Available experimental findings also argue against assuming that the effect is necessarily harmful. Topical NMN improved dermatitis-like signs in mice \[42\]. NMN suppressed several inflammatory transcripts in cultured human keratinocytes \[43\], and a mouse study combining NMN, decursin, and L-cysteine \[44\] reported improvement without isolating the contribution of NMN. In a small human study, topical NAC improved hydration and reduced transepidermal water loss \[45\]. None of these studies tested oral supplementation in dupilumab-treated patients. The evidence is insufficient for a general recommendation to avoid NMN or NAC because of the transcriptional signature.

### **5.4 Limitations & Next Steps**

Bulk GPL570 profiles cannot resolve cell abundance, cell-specific regulation, or metabolic flux. Gene-set membership could differ between downloaded and fallback lists. Metadata-based pairing and the identities of the four cohorts contributing to each pooled estimate should be confirmed against the cohort-level exports. Several estimates had high heterogeneity, and I² \= 0% with four cohorts does not establish uniformity. Baseline SCORAD pooling used only two cohorts; moreover, the code weighted correlations by the total baseline lesion count rather than the number with complete clinical data. Longitudinal correlations were unadjusted for treatment arm and multiple testing. The 16-week systemic parallel-arm and 15-day topical split-body trials differed in design, comparator, reference tissue, and duration. Their results cannot establish head-to-head or combination effects.

Validation should start with single-cell or spatial profiling to identify which cells carry each residual signal. Targeted metabolomics and isotope tracing could then distinguish NAD⁺ pool size from turnover and test SAM use, GSH synthesis, and leukotriene formation \[4\]. Prospective studies should prespecify clinical response, residual plaques, and subsequent flares as separate outcomes. An add-on trial could then test whether a residual marker identifies patients who benefit from treatment, rather than simply identifying patients whose skin still differs from healthy controls.

## **6\. Conclusion**

This secondary analysis of public AD skin transcriptomes found four distinguishable expression patterns: higher ADP-ribosylation alongside lower NMNAT1/2 expression, an elevated NNMT-minus-HNMT score, mast-cell and proximal FcεRI scores associated with a leukotriene–barrier endotype, and higher expression of selected cystine–glutathione–5-LOX genes despite weak or negative composite signals. Their relationships with severity differed. Mast-cell and NNMT-minus-HNMT scores tracked clinical change more closely than the GSH and leukotriene modules did.

At week 16 of dupilumab treatment, few participants exceeded the upper healthy-control threshold for NAMPT, NNMT, or mast-cell activation. In contrast, the PDE4 axis retained significant group-level elevation, PDE4C and GCLM remained above their thresholds in all evaluable treated participants, and PARP14, NMNAT1, and HNMT remained abnormal in substantial subsets. In a separate trial, crisaborole reduced the NAMPT–PARP and NNMT-minus-HNMT scores and lowered several individual transcripts, including PARP14, PDE4B, and PDE4D. Together, these findings identify measurable candidates for prospective studies of topical PDE4 add-on therapy or investigational PARP14 inhibition. They do not establish altered metabolic flux, supplement-induced flares, or clinical benefit from either treatment strategy.

## **References**

DOIs are provided where identified. For trial registrations, GEO accessions, and articles whose DOI could not be confirmed, the source record is linked instead. The journal DOIs for references 30, 42, and 44 could not be confirmed.

1. Guttman-Yassky E, Bissonnette R, Ungar B, et al. Dupilumab progressively improves systemic and cutaneous abnormalities in patients with atopic dermatitis. *J Allergy Clin Immunol*. 2019;143(1):155–172. doi:[10.1016/j.jaci.2018.08.022](https://doi.org/10.1016/j.jaci.2018.08.022)  
2. Hamilton JD, Suárez-Fariñas M, Dhingra N, et al. Dupilumab improves the molecular signature in skin of patients with moderate-to-severe atopic dermatitis. *J Allergy Clin Immunol*. 2014;134(6):1293–1300. doi:[10.1016/j.jaci.2014.10.013](https://doi.org/10.1016/j.jaci.2014.10.013)  
3. Bangert C, Rindler K, Krausgruber T, et al. Persistence of mature dendritic cells, TH2A, and Tc2 cells characterize clinically resolved atopic dermatitis under IL-4Rα blockade. *Sci Immunol*. 2021;6(55):eabe2749. doi:[10.1126/sciimmunol.abe2749](https://doi.org/10.1126/sciimmunol.abe2749)  
4. Liu L, Su X, Quinn WJ III, et al. Quantitative analysis of NAD synthesis-breakdown fluxes. *Cell Metab*. 2018;27(5):1067–1080.e5. doi:[10.1016/j.cmet.2018.03.018](https://doi.org/10.1016/j.cmet.2018.03.018)  
5. Luongo TS, Eller JM, Lu MJ, et al. SLC25A51 is a mammalian mitochondrial NAD⁺ transporter. *Nature*. 2020;588:174–179. doi:[10.1038/s41586-020-2741-7](https://doi.org/10.1038/s41586-020-2741-7)  
6. Ryu KW, Nandu T, Kim J, Challa S, DeBerardinis RJ, Kraus WL. Metabolic regulation of transcription through compartmentalized NAD⁺ biosynthesis. *Science*. 2018;360(6389):eaan5780. doi:[10.1126/science.aan5780](https://doi.org/10.1126/science.aan5780)  
7. Iwata H, Goettsch C, Sharma A, et al. PARP9 and PARP14 cross-regulate macrophage activation via STAT1 ADP-ribosylation. *Nat Commun*. 2016;7:12849. doi:[10.1038/ncomms12849](https://doi.org/10.1038/ncomms12849)  
8. Mehrotra P, Riley JP, Patel R, Li F, Voss L, Goenka S. PARP-14 functions as a transcriptional switch for Stat6-dependent gene activation. *J Biol Chem*. 2011;286(3):1767–1776. doi:[10.1074/jbc.M110.157768](https://doi.org/10.1074/jbc.M110.157768)  
9. Harden JL, Lewis SM, Lish SR, et al. The tryptophan metabolism enzyme L-kynureninase is a novel inflammatory factor in psoriasis and other inflammatory diseases. *J Allergy Clin Immunol*. 2016;137(6):1830–1840. doi:[10.1016/j.jaci.2015.09.055](https://doi.org/10.1016/j.jaci.2015.09.055)  
10. Ulanovskaya OA, Zuhl AM, Cravatt BF. NNMT promotes epigenetic remodeling in cancer by creating a metabolic methylation sink. *Nat Chem Biol*. 2013;9:300–306. doi:[10.1038/nchembio.1204](https://doi.org/10.1038/nchembio.1204)  
11. Yoshikawa T, Nakamura T, Yanai K. Histamine N-methyltransferase in the brain. *Int J Mol Sci*. 2019;20(3):737. doi:[10.3390/ijms20030737](https://doi.org/10.3390/ijms20030737)  
12. Haeggström JZ, Funk CD. Lipoxygenase and leukotriene pathways: biochemistry, biology, and roles in disease. *Chem Rev*. 2011;111(10):5866–5898. doi:[10.1021/cr200246d](https://doi.org/10.1021/cr200246d)  
13. Lam BK, Penrose JF, Freeman GJ, Austen KF. Expression cloning of a cDNA for human leukotriene C4 synthase. *Proc Natl Acad Sci U S A*. 1994;91(16):7663–7667. doi:[10.1073/pnas.91.16.7663](https://doi.org/10.1073/pnas.91.16.7663)  
14. Lu SC. Glutathione synthesis. *Biochim Biophys Acta*. 2013;1830(5):3143–3153. doi:[10.1016/j.bbagen.2012.09.008](https://doi.org/10.1016/j.bbagen.2012.09.008)  
15. Sato H, Tamba M, Ishii T, Bannai S. Cloning and expression of a plasma membrane cystine/glutamate exchange transporter composed of two distinct proteins. *J Biol Chem*. 1999;274(17):11455–11458. doi:[10.1074/jbc.274.17.11455](https://doi.org/10.1074/jbc.274.17.11455)  
16. Bissonnette R, Pavel AB, Diaz A, et al. Crisaborole and atopic dermatitis skin biomarkers: an intrapatient randomized trial. *J Allergy Clin Immunol*. 2019;144(5):1274–1289. doi:[10.1016/j.jaci.2019.06.047](https://doi.org/10.1016/j.jaci.2019.06.047)  
17. National Center for Biotechnology Information. Gene Expression Omnibus series GSE36842. [GEO data record](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE36842)  
18. National Center for Biotechnology Information. Gene Expression Omnibus series GSE107361. [GEO data record](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE107361)  
19. National Center for Biotechnology Information. Gene Expression Omnibus series GSE130588. [GEO data record](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE130588)  
20. National Center for Biotechnology Information. Gene Expression Omnibus series GSE32924. [GEO data record](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE32924)  
21. National Center for Biotechnology Information. Gene Expression Omnibus series GSE133477. [GEO data record](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE133477)  
22. *Study 103CvD v3: multi-cohort meta-analysis, dupilumab residual persistence & Stratum LINCS bridge*. Unpublished master summary. November 29, 2026\.  
23. Liberzon A, Subramanian A, Pinchback R, Thorvaldsdóttir H, Tamayo P, Mesirov JP. Molecular signatures database (MSigDB) 3.0. *Bioinformatics*. 2011;27(12):1739–1740. doi:[10.1093/bioinformatics/btr260](https://doi.org/10.1093/bioinformatics/btr260)  
24. DerSimonian R, Laird N. Meta-analysis in clinical trials. *Control Clin Trials*. 1986;7(3):177–188. doi:[10.1016/0197-2456(86)90046-2](https://doi.org/10.1016/0197-2456\(86\)90046-2)  
25. Hedges LV. Distribution theory for Glass’s estimator of effect size and related estimators. *J Educ Stat*. 1981;6(2):107–128. doi:[10.3102/10769986006002107](https://doi.org/10.3102/10769986006002107)  
26. Benjamini Y, Hochberg Y. Controlling the false discovery rate: a practical and powerful approach to multiple testing. *J R Stat Soc Series B Stat Methodol*. 1995;57(1):289–300. doi:[10.1111/j.2517-6161.1995.tb02031.x](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x)  
27. Sidbury R, Alikhan A, Bercovitch L, et al. Guidelines of care for the management of atopic dermatitis in adults with topical therapies. *J Am Acad Dermatol*. 2023;89(1):e1–e20. doi:[10.1016/j.jaad.2022.12.029](https://doi.org/10.1016/j.jaad.2022.12.029)  
28. Arcutis Biotherapeutics. INTEGUMENT-1: roflumilast cream in atopic dermatitis. ClinicalTrials.gov identifier: NCT04773587. [Trial registration](https://clinicaltrials.gov/study/NCT04773587)  
29. Arcutis Biotherapeutics. INTEGUMENT-2: roflumilast cream in atopic dermatitis. ClinicalTrials.gov identifier: NCT04773600. [Trial registration](https://clinicaltrials.gov/study/NCT04773600)  
30. Polasek TM, Cole A, Bozón V, et al. First-in-human phase 1 study to evaluate the clinical pharmacology properties of RBN-3143, a novel inhibitor of mono-adenosine diphosphate ribosyltransferase-PARP14. *Clin Pharmacol Drug Dev*. 2025\. [PubMed record](https://pubmed.ncbi.nlm.nih.gov/40304706/)  
31. Krishnamurthy P, Da-Silva-Arnold S, Turner MJ, Travers JB, Kaplan MH. Poly-ADP ribose polymerase-14 limits severity of allergic skin disease. *Immunology*. 2017;152(3):451–461. doi:[10.1111/imm.12782](https://doi.org/10.1111/imm.12782)  
32. Ferguson L, Futamura M, Vakirlis E, et al. Leukotriene receptor antagonists for eczema. *Cochrane Database Syst Rev*. 2018;(10):CD011224. doi:[10.1002/14651858.CD011224.pub2](https://doi.org/10.1002/14651858.CD011224.pub2)  
33. Yang CS, Jividen K, Spencer A, et al. Ubiquitin modification by the E3 ligase/ADP-ribosyltransferase Dtx3L/Parp9. *Mol Cell*. 2017;66(4):503–516.e5. doi:[10.1016/j.molcel.2017.04.028](https://doi.org/10.1016/j.molcel.2017.04.028)  
34. Matterne U, Böhmer MM, Weisshaar E, Jupiter A, Carter B, Apfelbacher CJ. Oral H1 antihistamines as “add-on” therapy to topical treatment for eczema. *Cochrane Database Syst Rev*. 2019;(1):CD012167. doi:[10.1002/14651858.CD012167.pub2](https://doi.org/10.1002/14651858.CD012167.pub2)  
35. Oetjen LK, Mack MR, Feng J, et al. Sensory neurons co-opt classical immune signaling pathways to mediate chronic itch. *Cell*. 2017;171(1):217–228.e13. doi:[10.1016/j.cell.2017.08.006](https://doi.org/10.1016/j.cell.2017.08.006)  
36. He H, Suryawanshi H, Morozov P, et al. Single-cell transcriptome analysis of human skin identifies novel fibroblast subpopulation and enrichment of immune subsets in atopic dermatitis. *J Allergy Clin Immunol*. 2020;145(6):1615–1628. doi:[10.1016/j.jaci.2020.01.042](https://doi.org/10.1016/j.jaci.2020.01.042)  
37. Reynolds G, Vegh P, Fletcher J, et al. Developmental cell programs are co-opted in inflammatory skin disease. *Science*. 2021;371(6527):eaba6500. doi:[10.1126/science.aba6500](https://doi.org/10.1126/science.aba6500)  
38. Benyó Z, Gille A, Kero J, et al. GPR109A (PUMA-G/HM74A) mediates nicotinic acid-induced flushing. *J Clin Invest*. 2005;115(12):3634–3640. doi:[10.1172/JCI23626](https://doi.org/10.1172/JCI23626)  
39. Hanson J, Gille A, Zwykiel S, et al. Nicotinic acid- and monomethyl fumarate-induced flushing involves GPR109A expressed by keratinocytes and COX-2-dependent prostanoid formation in mice. *J Clin Invest*. 2010;120(8):2910–2919. doi:[10.1172/JCI42273](https://doi.org/10.1172/JCI42273)  
40. Andersson DA, Gentry C, Bevan S. TRPA1 has a key role in the somatic pro-nociceptive actions of hydrogen sulfide. *PLoS One*. 2012;7(10):e46917. doi:[10.1371/journal.pone.0046917](https://doi.org/10.1371/journal.pone.0046917)  
41. Samuni Y, Goldstein S, Dean OM, Berk M. The chemistry and biological activities of N-acetylcysteine. *Biochim Biophys Acta*. 2013;1830(8):4117–4129. doi:[10.1016/j.bbagen.2013.04.016](https://doi.org/10.1016/j.bbagen.2013.04.016)  
42. Gao JF, Tang L, Luo F, et al. Nicotinamide mononucleotide ameliorates DNFB-induced atopic dermatitis-like symptoms in mice by blocking activation of ROS-mediated JAK2/STAT5 signaling pathway. *Int Immunopharmacol*. 2022\. [PubMed record](https://pubmed.ncbi.nlm.nih.gov/35533554/)  
43. Nicotinamide mononucleotide and nicotinamide riboside attenuate cytokine production in human keratinocytes via suppression of p38 pathway. *Mol Biol Rep*. 2026;53(1):459. doi:[10.1007/s11033-026-11615-2](https://doi.org/10.1007/s11033-026-11615-2)  
44. Shin HR, Choi LY, Bae SH, et al. A mixture of nicotinamide mononucleotide, decursin, and L-cysteine lowered senescence-associated markers in vitro and was effective against 2,4-dinitrochlorobenzene-induced atopic dermatitis in vivo: an application of network pharmacology. 2025\. [PubMed record](https://pubmed.ncbi.nlm.nih.gov/40127227/)  
45. Nakai K, Yoneda K, Kubota Y. Effect of topical N-acetylcysteine on skin hydration/transepidermal water loss in healthy volunteers and atopic dermatitis patients. *Ann Dermatol*. 2015;27(4):450–451. doi:[10.5021/ad.2015.27.4.450](https://doi.org/10.5021/ad.2015.27.4.450)

