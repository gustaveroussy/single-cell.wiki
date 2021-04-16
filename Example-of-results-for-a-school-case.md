These results were generated on the Flamingo computing cluster of GR.

# The dataset:

For this example, I use the sc5p_v2_hs_PBMC_1k_5 sample from 10XGenomics (found here: https://support.10xgenomics.com/single-cell-vdj/datasets/4.0.0/sc5p_v2_hs_PBMC_1k).

It is Human PBMC sample from a Healthy Donor with:
* Gene Expression,
* BCR,
* TCR,
* ADT (named Feature Barcoding by 10XGenomics).

This sample contains average 1k cells and it was made by v2 chemistry technology.

# Preparation of the analysis:

## Make the ADT reference index:  
In sc5p_v2_hs_PBMC_1k_feature_ref.csv file (found here too: https://support.10xgenomics.com/single-cell-vdj/datasets/4.0.0/sc5p_v2_hs_PBMC_1k), we have the list of protein names and sequence of the ADT tag.
<details>
   <summary>sc5p_v2_hs_PBMC_1k_feature_ref.csv</summary>

| id | name | read | pattern | sequence | feature_type |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| CD3 | CD3_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | CTCATTGTAACTCCT | Antibody Capture |
| CD19 | CD19_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | CTGGGCAATTACTCG | Antibody Capture |
| CD45RA | CD45RA_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | TCAATCCTTCCGCTT | Antibody Capture |
| CD4 | CD4_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | TGTTCCCGCTCAACT | Antibody Capture |
| CD8a | CD8a_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | GCTGCGCTTTCCATT | Antibody Capture |
| CD14 | CD14_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | TCTCAGACCTCCGTA | Antibody Capture |
| CD16 | CD16_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | AAGTTCACTCTTTGC | Antibody Capture |
| CD56 | CD56_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | TTCGCCGCATTGAGT | Antibody Capture |
| CD25 | CD25_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | TTTGTCCTGTACGCC | Antibody Capture |
| CD45RO | CD45RO_TotaC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | CTCCGAATCATGTTG | Antibody Capture |
| PD-1 | PD-1_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | ACAGCGCCGTATTTA | Antibody Capture |
| TIGIT | TIGIT_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | TTGCTTACCGCCAGA | Antibody Capture |
| IgG1 | IgG1_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | GCCGGACGACATTAA | Antibody Capture |
| IgG2a | IgG2a_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | CTCCTACCTAAACTG | Antibody Capture |
| IgG2b | IgG2b_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | ATATGTATCACGCGA | Antibody Capture |
| CD127 | CD127_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | GTGTGTTGTCCTATG | Antibody Capture |
| CD15 | CD15_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | TCACCAGTACCTAGT | Antibody Capture |
| CD197_(CCR7) | CD197_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | AGTTCAGTCAACCGA | Antibody Capture |
| HLA-DR | HLA-DR_TotalC | R2 | ^NNNNNNNNNN(BC)NNNNNNNNN | AATAGCGAGCAAGTA | Antibody Capture |
</details>

#### 1. Make the fasta file (thanks to the sc5p_v2_hs_PBMC_1k_feature_ref.csv file)
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/INDEX_ADT/ADT.fa</summary>

```
>CD3
CTCATTGTAACTCCT
>CD19
CTGGGCAATTACTCG
>CD45RA
TCAATCCTTCCGCTT
>CD4
TGTTCCCGCTCAACT
>CD8a
GCTGCGCTTTCCATT
>CD14
TCTCAGACCTCCGTA
>CD16
AAGTTCACTCTTTGC
>CD56
TTCGCCGCATTGAGT
>CD25
TTTGTCCTGTACGCC
>CD45RO
CTCCGAATCATGTTG
>PD-1
ACAGCGCCGTATTTA
>TIGIT
TTGCTTACCGCCAGA
>IgG1
GCCGGACGACATTAA
>IgG2a
CTCCTACCTAAACTG
>IgG2b
ATATGTATCACGCGA
>CD127
GTGTGTTGTCCTATG
>CD15
TCACCAGTACCTAGT
>CCR7
AGTTCAGTCAACCGA
>HLA-DR
AATAGCGAGCAAGTA
```
</details>

#### 2. Make the tr2gs file (thanks to the sc5p_v2_hs_PBMC_1k_feature_ref.csv file)
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/INDEX_ADT/ADT_tr2gs.txt</summary>

```
transcript gene gene_name
CD3 CD3 CD3
CD19 CD19 CD19
CD45RA CD45RA CD45RA
CD4 CD4 CD4
CD8a CD8a CD8a
CD14 CD14 CD14
CD16 CD16 CD16
CD56 CD56 CD56
CD25 CD25 CD25
CD45RO CD45RO CD45RO
PD-1 PD-1 PD-1
TIGIT TIGIT TIGIT
IgG1 IgG1 IgG1
IgG2a IgG2a IgG2a
IgG2b IgG2b IgG2b
CD127 CD127 CD127
CD15 CD15 CD15
CCR7 CCR7 CCR7
HLA-DR HLA-DR HLA-DR
```
</details>

#### 3. Make the index
```
cd '/mnt/beegfs/userdata/m_aglave/pipeline/INDEX_ADT/'
kallisto index 'ADT.fa' -i 'ADT.kidx' --kmer-size=15
```

## Make the Configuration Parameter file:
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/Params.yaml</summary>

```yaml
Steps: ["Alignment_countTable_GE","Alignment_countTable_ADT","Alignment_annotations_TCR_BCR","Droplets_QC_GE","Filtering_GE","Norm_DimRed_Eval_GE","Clust_Markers_Annot_GE","Adding_ADT","Adding_TCR","Adding_BCR","Cerebro"]

############################################ GE (RNA) ############################################

Alignment_countTable_GE:
  ### Project
  sample.name.ge : ["sc5p_v2_hs_PBMC_1k_5gex"]
  input.dir.ge : "/mnt/beegfs/userdata/m_aglave/pipeline/fastq_10X/"
  output.dir.ge : "/mnt/beegfs/userdata/m_aglave/pipeline/Results/"
  sctech : "10xv2"
  kindex.ge : "/mnt/beegfs/database/bioinfo/single-cell/INDEX/KB-python_KALLISTO/0.24.4_0.46.2/homo_sapiens/GRCh38/Ensembl/r99/cDNA_LINCs_MIRs/GRCH38_r99_cDNA_linc_mir.kidx"
  tr2g.file.ge : "/mnt/beegfs/database/bioinfo/single-cell/INDEX/KB-python_KALLISTO/0.24.4_0.46.2/homo_sapiens/GRCh38/Ensembl/r99/cDNA_LINCs_MIRs/GRCH38_r99_cDNA_linc_mir_tr2gs.txt"
  reference.txt: "Ensembl reference transcriptome v99 corresponding to the homo sapiens GRCH38 build"

Droplets_QC_GE:
  author.name : "marine aglave"
  author.mail : "marine.aglave@gustaveroussy.fr"

Norm_DimRed_Eval_GE:
  eval.markers : "GAPDH"

Clust_Markers_Annot_GE:
  markfile : "/mnt/beegfs/userdata/m_aglave/pipeline/markfile.xlsx"
  keep.dims : 32
  keep.res : 0.9

############################################ ADT ############################################

Alignment_countTable_ADT:
  sample.name.adt : ["sc5p_v2_hs_PBMC_1k_5fb"]
  input.dir.adt : "/mnt/beegfs/userdata/m_aglave/pipeline/fastq_10X/"
  output.dir.adt : "/mnt/beegfs/userdata/m_aglave/pipeline/Results/"
  kindex.adt : "/mnt/beegfs/userdata/m_aglave/pipeline/INDEX_ADT/ADT.kidx"
  tr2g.file.adt : "/mnt/beegfs/userdata/m_aglave/pipeline/INDEX_ADT/ADT_tr2gs.txt"

Adding_ADT:
  gene.names: "CD3G,CD19,PTPRC, CD4,CD8A,CD14,FCGR3A,NCAM1,IL2RA,PTPRC,PDCD1,TIGIT,IGHG1,IGHG2,IGHG2,IL7R,FUT4,CCR7,HLA-DRA"

############################################ TCR/BCR ############################################

Alignment_annotations_TCR_BCR:
  sample.name.tcr : ["sc5p_v2_hs_PBMC_1k_t"]
  input.dir.tcr : "/mnt/beegfs/userdata/m_aglave/pipeline/fastq_10X/"
  sample.name.bcr : ["sc5p_v2_hs_PBMC_1k_b"]
  input.dir.bcr : "/mnt/beegfs/userdata/m_aglave/pipeline/fastq_10X/"
  output.dir.tcr_bcr : "/mnt/beegfs/userdata/m_aglave/pipeline/Results/"
```
</details>

## Make the Markfile (Additional files):
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/markfile.xlsx</summary>

| Genes | Signatures |
| ------------- | ------------- |
| IL7R | Naive_CD4_T |
| CCR7 | Naive_CD4_T |
| CD14 | CD14_Mono |
| LYZ | CD14_Mono |
| IL7R | Memory_CD4 |
| S100A4 | Memory_CD4 |
| MS4A1 | B |
| CD8A | CD8_T |
| FCGR3A | FCGR3A_Mono |
| MS4A7 | FCGR3A_Mono |
| GNLY | NK |
| NKG7 | NK |
| FCER1A | DC |
| CST3 | DC |
| PPBP | Platelet |
</details>

# Launch of the analysis:
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/launcher.sh</summary>

```
#!/bin/bash

########################################################################
## Single-cell script to launch single-cell pipeline
##
## using: sbatch /mnt/beegfs/userdata/m_aglave/pipeline/launcher.sh
########################################################################
#SBATCH --job-name=pipeline_sc
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=5G
#SBATCH --partition=mediumq

conda activate /mnt/beegfs/userdata/m_aglave/.environnement_conda/single_cell_user
module load singularity

path_to_configfile="/mnt/beegfs/userdata/m_aglave/pipeline/Params.yaml"
path_to_pipeline="/mnt/beegfs/pipelines/single-cell"

snakemake --profile ${path_to_pipeline}/profiles/slurm -s ${path_to_pipeline}/Snakefile --configfile ${path_to_configfile}

conda deactivate

```
</details>

# Interpretation of results:
See [Arborescence of all results](https://github.com/gustaveroussy/single-cell/wiki/Arborescence-of-all-results) for understand the arborecence.
The .rda files are snapshots of data at key points in the analysis.

## Quality control of reads:  
```bash
#provided by the Alignment_countTable_GE step
/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/QC_reads/sc5p_v2_hs_PBMC_1k_5gex_GE_RAW.html
#provided by the Alignment_countTable_ADT step
/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5fb_ADT/QC_reads/sc5p_v2_hs_PBMC_1k_5fb_ADT_RAW.html
#provided by the Alignment_annotations_TCR_BCR step
/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_t_TCR/QC_reads/sc5p_v2_hs_PBMC_1k_t_TCR_RAW.html
/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_b_BCR/QC_reads/sc5p_v2_hs_PBMC_1k_b_BCR_RAW.html
```
It is a classical way to make controle-quality of reads. We can check the number of reads, the reads lentgh (R1 = Barcodes + UMI; R2 = ARN) and other usual metrics.  
If there are duplicated reads, it's totally normal, it's the role of UMI to correct the PCR duplicates.

## Quality control of droplets:  
### The saturation plot:
Provided by the Droplets_QC_GE step.
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/QC_droplets/sc5p_v2_hs_PBMC_1k_5gex_GE_kneeplot.png</summary>

/example/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/QC_droplets/sc5p_v2_hs_PBMC_1k_5gex_GE_kneeplot.png
</details>

It's a representation of the number of genes by droplet acording to the number of UMIs by droplet. The droplet with the less of genes and the less of UMI are the empty droplets (containing the ambiant RNA).  
The red line is the trend curve. If the curve forms a plateau at the top, then all the genes have been discovered.

### The kneeplot:
Provided by the Droplets_QC_GE step.
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/QC_droplets/sc5p_v2_hs_PBMC_1k_5gex_GE_saturation_plot.png</summary>

/example/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/QC_droplets/sc5p_v2_hs_PBMC_1k_5gex_GE_saturation_plot.png
</details>

It's a representation of the number of UMIs by droplet rank. The top plateau corresponds to the real cells and the bottom plateau corresponds to the empty droplets. We must to see this 2 plateaus for a good identification of empty droplets.  
Between this 2 plateaus, there are little cells or heterogeneous empty droplets. The Knee Line and the Inflection Line are the caracteristic lines computed by the emptyDrops() function.

### Histograms:
Provided by the Droplets_QC_GE step.
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/QC_droplets/sc5p_v2_hs_PBMC_1k_5gex_GE_QChist.png</summary>

/example/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/QC_droplets/sc5p_v2_hs_PBMC_1k_5gex_GE_QChist.png  
</details>

At this step, the empty droplets are removed.  
It's a representation of the cells frequencies according to the number of genes (nFeatures_RNA), the number of transcripts (nCount_RNA), the percentage of mitochondrial transcripts (%mito) and the percentage of ribosomal transcripts (%ribo). The red lines are the thresholds choosen. In the title of each histogram there is the threshold and the the number of kept cell if the threshold is applied.  
Cells must have less than 20% of mitochondrial RNA for publication, and in general, we use a value within 5% (20%, 15%, 10% or 5%). Here many cells have less than 20% so the cells are not dying. We could even set the threshold at 15%, or even 10%, to keep only the best quality cells.  
For the percentage of ribosomal RNA are rarely filtered.  
For the number of genes and the number of transcripts, the filtering depends on data.  

## Filtering
### Histograms:
Provided by the Filtering_GE step.
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSKEPT/sc5p_v2_hs_PBMC_1k_5gex_GE_QChist.png</summary>

/example/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSKEPT/sc5p_v2_hs_PBMC_1k_5gex_GE_QChist.png
</details>

It is the same histogram as before, but **after** filtering by the number of genes, the number of transcripts, the percentage of mitochondrial transcripts and the percentage of ribosomal transcripts, and **before** removing the doublets.

<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSFILTER_all/sc5p_v2_hs_PBMC_1k_5gex_GE_QChist.png</summary>

/example/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSFILTER_all/sc5p_v2_hs_PBMC_1k_5gex_GE_QChist.png
</details>

It is the same histogram as before but **after** filtering by the number of genes, the number of transcripts, the percentage of mitochondrial transcripts and the percentage of ribosomal transcripts, and **after** removing the doublets.

### Cell Cycle and Doublet identification:
Provided by the Filtering_GE step.
Cell cycle is compute at this step, followed by the doublets indentification. To be sure that the identified doublets do not only correspond to cells in the G2M phase of the cell cycle, a full data analysis is performed with default settings.  

<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSKEPT/LogNormalize/pca/pca_15_0.8/sc5p_v2_hs_PBMC_1k_5gex_GE_RNA_pca_uMAP_dim15_res0.8.png</summary>

/example/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSKEPT/LogNormalize/pca/pca_15_0.8/sc5p_v2_hs_PBMC_1k_5gex_GE_RNA_pca_uMAP_dim15_res0.8.png
</details>

<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5gex_GE
/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSKEPT/LogNormalize/pca/pca_15_0.8/sc5p_v2_hs_PBMC_1k_5gex_GE_RNA_pca_uMAP3d_dim15_res0.8.png</summary>

/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSKEPT/LogNormalize/pca/pca_15_0.8/sc5p_v2_hs_PBMC_1k_5gex_GE_RNA_pca_uMAP3d_dim15_res0.8.png
</details>

These graphs correspond to the 2D and 3D umaps of the data, and there are not really important at this step of the analysis because it is made with default parameters.

<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5gex_GE
/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSKEPT/LogNormalize/pca/pca_15_0.8/technical/sc5p_v2_hs_PBMC_1k_5gex_GE_technical_MULTI_ALL_uMAPs.png</summary>

/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSKEPT/LogNormalize/pca/pca_15_0.8/technical/sc5p_v2_hs_PBMC_1k_5gex_GE_technical_MULTI_ALL_uMAPs.png
</details>

This group of graphs corresponds to the plotting of biases on the umap. We can see doublets (compute by the 2 available methods), the attribution of the cell cycle (compute by seurat and cyclone) and the other biases.  
Here we can see that cells in G2M phase are not just doublets and vice versa. So no problème we can filtering doublets. If there is a correspondance maybe you only need to use one doublet detection method, or not filter them.  
The other graphs in this folder (technical) are not really usefull, they correspond to the grouped graphs.

### Statistics:
Provided by the Filtering_GE step.
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSFILTER_all/sc5p_v2_hs_PBMC_1k_5gex_GE_stat.txt</summary>

| Droplet_Quality.captured_droplet | 126489 |
| :-----------: | :-----------: |
| **Droplet_Quality.total_number_UMI** | **6396083** | #total number of droplet
| **Droplet_Quality.estimated_cells** | **999** |
| **Droplet_Quality.estimated_UMI** | **5921899** |
| **Droplet_Quality.fraction_read_in_cells** | **0,925863376** |
| **Cells_Quality.mito_summary.Median** | **0,060727394** |
| **Cells_Quality.ribo_summary.Median** | **0,250747384** |
| **Cells_Quality.stress_summary.Median** | **0,024495249** |
| **Cells_Quality.filter_cells_genes** | **990** |
| **Cells_Quality.filter_cells_counts** | **986** |
| **Cells_Quality.genes_per_cell_summary.Median** | **1950** |
| **Cells_Quality.UMI_per_cell_summary.Median** | **5811** |
| **After_QC_cells_filtering.estim_cells_G1** | **524** |
| **After_QC_cells_filtering.estim_cells_G2M** | **75** |
| **After_QC_cells_filtering.estim_cells_S** | **309** |
| **After_QC_cells_filtering.Genes_covered** | **17509** |
| **After_QC_cells_feature_filtering.estim_doublets** | **37** |
| **Final_Cells_Quality.mito_summary.Median** | **0,059534467** |
| **Final_Cells_Quality.ribo_summary.Median** | **0,269800514** |
| **Final_Cells_Quality.stress_summary.Median** | **0,024631315** |
| **Final_Cells_Quality.genes_per_cell_summary.Median** | **1964** |
| **Final_Cells_Quality.UMI_per_cell_summary.Median** | **5956** |
| **Final_Cells_Quality.nb_genes** | **17509** |
| **Final_Cells_Quality.nb_cells** | **871** |
</details>

This file summarizes some statistics throughout the filters performed (the filters are accumulated progressively in the table).

| <u>Raw data</u> ||
| ----------- | ----------- |
| Droplet_Quality.captured_droplet | number of total detected droplets |
| Droplet_Quality.total_number_UMI | number of total UMI (after UMI deduplication) |

| <u>After removing empty droplets</u> ||
| ----------- | ----------- |
| Droplet_Quality.estimated_cells | number of cells after removing empty droplets |
| Droplet_Quality.estimated_UMI | number of UMI after removing empty droplets |
| Droplet_Quality.fraction_read_in_cells | the number of UMI after removing empty droplets divided by the number of UMI before removing empty droplets |
| Cells_Quality.mito_summary.Median | median of mitochondrial RNA after removing empty droplets, before other filters |
| Cells_Quality.ribo_summary.Median | median of ribosomal RNA after removing empty droplets, before other filters |
| Cells_Quality.stress_summary.Median | median of mecanis stress RNA after removing empty droplets, before other filters |
| Cells_Quality.filter_cells_genes | number of cells after removing empty droplets, if filtering on genes |
| Cells_Quality.filter_cells_counts | number of cells after removing empty droplets, if filtering on counts |
| Cells_Quality.genes_per_cell_summary.Median | median of the number of gene per cell after removing empty droplets, before other filters |
| Cells_Quality.UMI_per_cell_summary.Median | median of the number of UMI per cell after removing empty droplets, before other filters |

| <u>After removing bad quality cells</u> ||
| ----------- | ----------- |
| After_QC_cells_filtering.estim_cells_G1 | number of cells in G1 phase, after filtering |
| After_QC_cells_filtering.estim_cells_G2M | number of cells in G2M phase, after filtering |
| After_QC_cells_filtering.estim_cells_S | number of cells in S phase, after filtering |
| After_QC_cells_filtering.Genes_covered | number of genes, after filtering |

| <u>After removing rare genes</u> ||
| ----------- | ----------- |
| After_QC_cells_feature_filtering.estim_doublets | number of doublets, after filtering genes |

| <u>After all filtering</u> ||
| ----------- | ----------- |
| Final_Cells_Quality.mito_summary.Median | median of mitochondrial RNA after all filtering |
| Final_Cells_Quality.ribo_summary.Median | median of ribosomal RNA after all filtering |
| Final_Cells_Quality.stress_summary.Median | median of mecanic stress RNA after all filtering |
| Final_Cells_Quality.genes_per_cell_summary.Median | median of the number of gene per cell after all fitering |
| Final_Cells_Quality.UMI_per_cell_summary.Median | median of the number of UMI per cell after all fitering |
| Final_Cells_Quality.nb_genes | total number of genes |
| Final_Cells_Quality.nb_cells | total number of cells | 

## Normalization, Dimension Reduction and Clustering
### Correlation graph:
Provided by the Norm_DimRed_Eval_GE step.
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSFILTER_all/SCTransform/pca/sc5p_v2_hs_PBMC_1k_5gex_GE_SCT_pca_dims.bias.cor.png</summary>

/example/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C2000_M0-0.22_R0-0.9_G5/DOUBLETSFILTER_all/SCTransform/pca/sc5p_v2_hs_PBMC_1k_5gex_GE_SCT_pca_dims.bias.cor.png
</details>

This graph represent the correlation between potential biases and each dimension, after nomalization and dimension reduction.

Clust_Markers_Annot_GE
Adding_ADT
Adding_TCR
Adding_BCR
Cerebro