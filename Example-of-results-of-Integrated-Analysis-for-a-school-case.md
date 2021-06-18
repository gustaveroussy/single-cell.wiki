# Make the integrated analysis


## 1- Make the Configuration Parameter file:

We will do the integration, normalization, dimension reduction, and evaluate the biais and the clustering. Alignment, quality control and filtering have already been done in the individual sample analyzes (see [Example of results of Individual Analysis for a school case](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-of-Individual-Analysis-for-a-school-case#make-the-analysis) for more information).
To simplify the explanation, we will focus on an integration by `Seurat`, but other integration methods are available.
For `Seurat` integration, individual normalization by `SCTransform` are kept.
I advise to put the integration method in the name you give to the integrated object (here: `name.int : ["sc5p_v2_hs_PBMC_Int_Seurat"]``).

<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Params_int.yaml</summary>

```yaml
Steps: ["Int_Norm_DimRed_Eval_GE"]

Int_Norm_DimRed_Eval_GE :
  name.int : ["sc5p_v2_hs_PBMC_Int_Seurat"]
  input.list.rda : ["/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_individual_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C1000_M0-0.15_R0-1_G5/DOUBLETSFILTER_all/SCTransform/pca/dims35_res1.2/sc5p_v2_hs_PBMC_1k_5gex_GE_SCTransform_pca_35_1.2_ADT_TCR_BCR.rda,/mnt/beegfs/userdata/m_aglave/pipeline/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_10k_5gex_GE/F200_C1000_M0-0.15_R0-1_G5/DOUBLETSFILTER_all/SCTransform/pca/dims33_res0.4/sc5p_v2_hs_PBMC_10k_5gex_GE_SCTransform_pca_33_0.4_ADT_TCR_BCR.rda"]
  output.dir.int : ["/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/"]
  eval.markers : "GAPDH"
  author.name : "marine aglave"
  author.mail : "marine.aglave@gustaveroussy.fr, bigr@gustaveroussy.fr"
  integration.method : "Seurat"

  ```
  </details>

## 1- Launch of the analysis:

For the traceability of the analysis, I prefer to put the command lines in a script, but it is not mandatory.
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/launcher_int.sh</summary>

```bash
#!/bin/bash

########################################################################
## Single-cell script to launch single-cell pipeline
##
## using: sbatch /mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/launcher_int.sh
########################################################################
#SBATCH --job-name=pipeline_sc
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=1G
#SBATCH --partition=mediumq

source /mnt/beegfs/software/conda/etc/profile.d/conda.sh
conda activate /mnt/beegfs/userdata/m_aglave/.environnement_conda/single_cell_user
module load singularity

path_to_configfile="/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Params_int.yaml"
path_to_pipeline="/mnt/beegfs/pipelines/single-cell"

snakemake --profile ${path_to_pipeline}/profiles/slurm -s ${path_to_pipeline}/Snakefile --configfile ${path_to_configfile}

conda deactivate

```
</details>

```bash
sbatch /mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/launcher_int.sh
```

## 1- Interpretation of results:

The Int_Norm_DimRed_Eval_GE step corresponds to the Norm_DimRed_Eval_GE step but with an integration step beforehand.
The results, their interpretations, and their conclusions, are similar to those described in the Norm_DimRed_Eval_GE section of the individual sample analysis.
Thus, I would develop the analysis succinctly. For more details, please refer to the section [Normalization, Dimension Reduction, Biases and Clustering Evaluation of Individual analysis](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-of-Individual-Analysis-for-a-school-case#normalization-dimension-reduction-and-clustering).

### Integration, Normalization and Dimension Reduction
#### Correlation graph:
*Provided by the Int_Norm_DimRed_Eval_GE step.*
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat_dims.bias.cor.png</summary>

   <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat_dims.bias.cor.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat_dims.bias.cor"></p>
</details>

This graph represent the correlation between potential biases and each dimension, after nomalization and dimension reduction.
Here, we choose an intergration by `Seurat` so the individual normalization is kept and we can't correct biases (we will be able to estimate the impact of the biases on the final umap results).


### Dimensions and Clustering
#### UMAPs graph:
*Provided by the Int_Norm_DimRed_Eval_GE step.*
<details>
  <summary>/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/</summary>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat3_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat3_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat3_ALLres"></p>
  </details>


  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat7_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat7_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat7_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat9_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat9_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat9_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat11_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat11_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat11_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat13_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat13_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat13_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat15_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat15_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat15_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat17_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat17_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat17_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat19_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat19_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat19_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat21_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat21_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat21_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat23_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat23_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat23_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat25_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat27_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat25_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat27_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat27_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat27_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat29_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat29_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat29_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat31_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat31_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat31_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat33_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat33_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat33_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat35_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat35_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat35_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat37_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat37_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat37_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat39_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat39_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat39_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat41_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat41_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat41_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat43_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat43_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat43_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat45_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat45_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat45_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat47_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat47_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat47_ALLres"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat49_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/uMAPs/sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat49_ALLres.png" title="sc5p_v2_hs_PBMC_Int_Seurat_uMAPs_integrated_pca_Seurat49_ALLres"></p>
  </details>

</details>


To identify the number of dimensions to keep for clustering as well as the adequate resolution, the pipeline has drawn all possible umaps according to these 2 parameters.
We have to look at all the umaps and choose the one that seems to be the most "beautiful": cluster well isolated from each other, cells well grouped within its cluster.
We know ​​the expected number of clusters because we performed the individual analysis of each sample, so we know the cell types (or cell subtypes) present.


#### clustree plots
The clutree plot is a tree plot to observe the influence of a parameter on the results.
Here we measure the evolution of the membership of cells to a cluster:
* the resolution is fixed and the number of dimensions to keep evolves:
<details>
  <summary>/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution</summary>

  *Provided by the Int_Norm_DimRed_Eval_GE step.*  

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.1.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.1.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.1"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.2.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.2.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.2"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.3.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.3.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.3"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.4.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.4.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.4"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.5.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.5.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.5"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.6.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.6.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.6"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.7.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.7.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.7"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.8.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.8.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.8"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.9.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.9.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res0.9"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res1.0.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res1.0.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res1.0"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res1.1.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res1.1.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res1.1"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_res1.2.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/louvain_resolution/sc5p_v2_hs_PBMC_Int_Seurat_integrated_res1.2.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_res1.2"></p>
  </details>

</details>

* the number of dimensions to keep is fixed and the resolution evolves:
<details>
  <summary>/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/</summary>
  *Provided by the Int_Norm_DimRed_Eval_GE step.*

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat3.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat3.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat3"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat5.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat5.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat5"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat7.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat7.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat7"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat9.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat9.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat9"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat11.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat11.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat11"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat13.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat13.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat13"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat15.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat15.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat15"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat17.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat17.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat17"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat19.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat19.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat19"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat21.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat21.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat21"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat23.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat23.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat23"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat25.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat25.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat25"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat27.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat27.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat27"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat29.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat29.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat29"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat31.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat31.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat31"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat33.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat33.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat33"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat35.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat35.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat35"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat37.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat37.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat37"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat39.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat39.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat39"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat41.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat41.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat41"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat43.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat43.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat43"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat45.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat45.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat45"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat47.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat47.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat47"></p>
  </details>

  <details>
    <summary>sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat49.png</summary>
    <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/INTEGRATED/sc5p_v2_hs_PBMC_Int_Seurat/SCTransform/pca/clustree_integrated_pca_Seurat/dimensions/sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat49.png" title="sc5p_v2_hs_PBMC_Int_Seurat_integrated_pca_Seurat49"></p>
  </details>


</details>

The goal is that the membership of the cells in a cluster remains relatively stable.

Here, the umap are very stable across different dimensions.
I choose 29 dimensions and a resolution of 0.6. The clusters seem more grouped together and contaminate each other less.
In the sample sc5p_v2_hs_PBMC_10k_5gex there are about twenty clusters, but these are mainly CD4 + and CD8 + T lymphocyte subtypes. These subtypes are not present in the sc5p_v2_hs_PBMC_1k_5gex sample.  
The integration between the 2 samples seems to have made "disappear" the biological information which made it possible to identify these subtypes.  
Therefore:  
- either the information of the subtypes has been relegated to higher dimensions (since we are only testing the first 50 dimensions),
- or the information of the subtypes has too little impact on the dimensions compared to the information of the cell types.
So if we were to get the cell subtypes we would have to redo the analysis up to 100 dimensions (edit: I have tested up to 100 dimensions but the cell subtypes are still not visible, so the second guess should be correct and it will be difficult for us to get them).


## 2- Make the Configuration Parameter file:

We will do the clustering, find the marker genes, make the annotation, add ADT, add TCR, add BCR and convert main results into a cerebro object.
We keep the same Configuration Parameter file, but we add Int_Clust_Markers_Annot_GE, Int_Adding_ADT, Int_Adding_TCR, Int_Adding_BCR and Cerebro steps. Some parameters (as `name.int` and `input.rda.int`) will be determined automatically thanks to the Int_Norm_DimRed_Eval_GE step.

<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Params.yaml</summary>

```yaml
# Yaml file for single-cell pipeline
Steps: ["Int_Norm_DimRed_Eval_GE","Int_Clust_Markers_Annot_GE","Int_Adding_ADT","Int_Adding_TCR","Int_Adding_BCR","Cerebro"]

Int_Norm_DimRed_Eval_GE :
  name.int : ["sc5p_v2_hs_PBMC_Int_Seurat"]
  input.list.rda : ["/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_individual_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C1000_M0-0.15_R0-1_G5/DOUBLETSFILTER_all/SCTransform/pca/dims35_res1.2/sc5p_v2_hs_PBMC_1k_5gex_GE_SCTransform_pca_35_1.2_ADT_TCR_BCR.rda,/mnt/beegfs/userdata/m_aglave/pipeline/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_10k_5gex_GE/F200_C1000_M0-0.15_R0-1_G5/DOUBLETSFILTER_all/SCTransform/pca/dims33_res0.4/sc5p_v2_hs_PBMC_10k_5gex_GE_SCTransform_pca_33_0.4_ADT_TCR_BCR.rda"]
  output.dir.int : ["/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/"]
  eval.markers : "GAPDH"
  author.name : "marine aglave"
  author.mail : "marine.aglave@gustaveroussy.fr, bigr@gustaveroussy.fr"
  integration.method : "Seurat"

Int_Clust_Markers_Annot_GE:
  keep.dims : 29
  keep.res : 0.6

Int_Adding_ADT:
  samples.name.adt: ["sc5p_v2_hs_PBMC_1k_5fb,sc5p_v2_hs_PBMC_10k_5fb"]
  input.dirs.adt: ["/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_individual_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_1k_5fb_ADT/KALLISTOBUS/,/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_10k_5fb_ADT/KALLISTOBUS/"]
  gene.names: "CD3G,CD19,PTPRC,CD4,CD8A,CD14,FCGR3A,NCAM1,IL2RA,PTPRC,PDCD1,TIGIT,IGHG1,IGHG2,IGHG2,IL7R,FUT4,CCR7,HLA-DRA"

Int_Adding_TCR:
  vdj.input.files.tcr: ["/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_individual_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_1k_t_TCR/sc5p_v2_hs_PBMC_1k_t_TCR_CellRanger/outs/filtered_contig_annotations.csv,/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_10k_t_TCR/sc5p_v2_hs_PBMC_10k_t_TCR_CellRanger/outs/filtered_contig_annotations.csv"]

Int_Adding_BCR:
  vdj.input.files.bcr: ["/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_individual_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_1k_b_BCR/sc5p_v2_hs_PBMC_1k_b_BCR_CellRanger/outs/filtered_contig_annotations.csv,/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_10k_b_BCR/sc5p_v2_hs_PBMC_10k_b_BCR_CellRanger/outs/filtered_contig_annotations.csv"]

```
</details>
