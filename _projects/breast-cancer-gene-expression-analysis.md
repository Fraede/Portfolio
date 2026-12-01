---
layout: project
title: "Breast Cancer Gene Expression Analysis"
collection: projects
permalink: /projects/breast-cancer-gene-expression-analysis/
excerpt: "Analysis of breast cancer gene expression data using bioinformatics and statistical methods."
image: /assets/images/breast-cancer-project_volcano_plot.png
order: 1
domain: "Genomics & Bioinformatics"
date_label: "Nov 2025"
featured: true
result: "664 of 22,283 probe sets significantly altered between normal tissue and DCIS; ACTA2 declined steadily across all four stages."
role: "Independent project: analysis and written report"
tools: ["Python", "pandas", "SciPy", "statsmodels", "matplotlib", "GEO microarray data"]
repo: "https://github.com/Fraede/Breast-cancer-gene-expression-analysis"
report: "/assets/reports/Breast_Cancer_Gene_Expression_Report.pdf"
card: "Differential expression across 4 lesion stages (GSE16873); ACTA2 flagged as a candidate early marker."
---
## Project Overview

Breast tissue passes through recognizable stages on its way to cancer: histologically normal (HN) tissue, simple ductal hyperplasia (SDH), atypical ductal hyperplasia (ADH), and ductal carcinoma in situ (DCIS), the last pre-invasive stage. The changes in tissue structure are well described; the gene-expression changes behind them are less understood. This project used public microarray data to look for genes that shift steadily across all four stages, as candidate early markers.

The dataset, GEO accession GSE16873, holds Affymetrix U133A profiles of 40 laser-capture-microdissected samples from patients with ER+ sporadic breast cancer, each labeled with one of the four stages.

## Objectives

- Find genes differentially expressed between normal tissue and DCIS
- Track the strongest hits across all four lesion stages to find consistent trends
- Map probe IDs to gene names and interpret the top candidates against the literature
- Write the work up as a full scientific report

## Methods and Tools

- Python with pandas, NumPy, SciPy and statsmodels; matplotlib for figures
- Log<sub>2</sub> fold change (DCIS vs. HN) and a t-test for each of the 22,283 probe sets
- Significance threshold: |log<sub>2</sub> FC| &gt; 1 and p &lt; 0.05
- Volcano plot of all probe sets; stage-by-stage trend plots for the 10 lowest-p genes
- Platform annotation file to convert probe IDs to gene symbols

## Results

### Differential Expression Analysis

![Volcano Plot]({{ site.baseurl }}/assets/images/breast-cancer-project_volcano_plot.png)

*664 of the 22,283 probe sets passed the threshold (red). All 10 genes with the lowest p-values were downregulated in DCIS, among them PDLIM4, CRYAB, ACTA2, KRT15 and TP63.*

### Expression Trends

![Expression Trends]({{ site.baseurl }}/assets/images/breast-cancer-project_trend_plot.png)

*Mean expression of the top genes across HN, SDH, ADH and DCIS. ACTA2, a smooth-muscle actin gene expressed by myoepithelial cells, falls at every stage, which fits the early loss of the myoepithelial layer around the ducts.*

## Key Skills Demonstrated

- Biomedical data analysis
- Bioinformatics workflows
- Data visualization
- Statistical reasoning
- Scientific computing with Python

## Full Report

For a detailed description of the methods, analysis, results, and references, see the full report below.

[Download Full Project Report]({{ site.baseurl }}/assets/reports/Breast_Cancer_Gene_Expression_Report.pdf)


## Repository

[View the GitHub Repository](https://github.com/Fraede/Breast-cancer-gene-expression-analysis)

## Takeaways

This project strengthened my understanding of how computational methods can be applied to biological and medical datasets. It also reinforced the importance of careful data preprocessing, visualization, and interpretation when working with complex genomic information.
