# Make the grouped analysis


## 1- Make the Configuration Parameter file:

We will do the data merge, normalization (unless individual normalizations are kept), dimension reduction, and evaluate the biais and the clustering. Alignment, quality control and filtering have already been done in the individual sample analyzes (see [Example of results of Individual Analysis for a school case](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-of-Individual-Analysis-for-a-school-case#make-the-analysis) for more information).
To simplify the explanation, we will keep the normalizations by `SCTransform` to allow the comparison with the integration by `Seurat`, but we could test other methods.
I advise to save if you keep the individual normalizations (or not) in the name you give to the grouped object (here: `name.grp : ["sc5p_v2_hs_PBMC_Grp_keep"]`).

<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Params_grp.yaml</summary>

```yaml
Steps: ["Grp_Norm_DimRed_Eval_GE"]

Grp_Norm_DimRed_Eval_GE :
  name.grp : ["sc5p_v2_hs_PBMC_Grp_keep"]
  input.list.rda : ["/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_individual_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_1k_5gex_GE/F200_C1000_M0-0.15_R0-1_G5/DOUBLETSFILTER_all/NORMKEPT/pca/dims35_res1.2/sc5p_v2_hs_PBMC_1k_5gex_GE_SCTransform_pca_35_1.2_ADT_TCR_BCR.rda,/mnt/beegfs/userdata/m_aglave/pipeline/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/sc5p_v2_hs_PBMC_10k_5gex_GE/F200_C1000_M0-0.15_R0-1_G5/DOUBLETSFILTER_all/NORMKEPT/pca/dims33_res0.4/sc5p_v2_hs_PBMC_10k_5gex_GE_SCTransform_pca_33_0.4_ADT_TCR_BCR.rda"]
  output.dir.grp : ["/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/"]
  eval.markers : "GAPDH"
  author.name : "marine aglave"
  author.mail : "marine.aglave@gustaveroussy.fr, bigr@gustaveroussy.fr"
  keep.norm : TRUE
  #dims.max : 100

  ```
  </details>

## 1- Launch of the analysis:

For the traceability of the analysis, I prefer to put the command lines in a script, but it is not mandatory.
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/launcher_grp.sh</summary>

```bash
#!/bin/bash

########################################################################
## Single-cell script to launch single-cell pipeline
##
## using: sbatch /mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/launcher_grp.sh
########################################################################
#SBATCH --job-name=pipeline_sc
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=1G
#SBATCH --partition=mediumq

source /mnt/beegfs/software/conda/etc/profile.d/conda.sh
conda activate /mnt/beegfs/userdata/m_aglave/.environnement_conda/single_cell_user
module load singularity

path_to_configfile="/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Params_grp.yaml"
path_to_pipeline="/mnt/beegfs/pipelines/single-cell"

snakemake --profile ${path_to_pipeline}/profiles/slurm -s ${path_to_pipeline}/Snakefile --configfile ${path_to_configfile}

conda deactivate

```
</details>

```bash
sbatch /mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/launcher_grp.sh
```

## 1- Interpretation of results:

The Grp_Norm_DimRed_Eval_GE step corresponds to the Norm_DimRed_Eval_GE step but with a data merge step beforehand.
The results, their interpretations, and their conclusions, are similar to those described in the Norm_DimRed_Eval_GE section of the individual sample analysis.
Thus, I would develop the analysis succinctly. For more details, please refer to the section [Normalization, Dimension Reduction, Biases and Clustering Evaluation of Individual analysis](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-of-Individual-Analysis-for-a-school-case#normalization-dimension-reduction-and-clustering).

### Integration, Normalization and Dimension Reduction
#### Correlation graph:
*Provided by the Grp_Norm_DimRed_Eval_GE step.*
<details>
   <summary>/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/NO_INTEGRATED/sc5p_v2_hs_PBMC_Grp_keep/NORMKEPT/pca/sc5p_v2_hs_PBMC_Grp_keep_SCT_pca_dims.bias.cor.png</summary>

   <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/NO_INTEGRATED/sc5p_v2_hs_PBMC_Grp_keep/NORMKEPT/pca/sc5p_v2_hs_PBMC_Grp_keep_SCT_pca_dims.bias.cor.png" title="sc5p_v2_hs_PBMC_Grp_keep_SCT_pca_dims.bias.cor"></p>
</details>

This graph represent the correlation between potential biases and each dimension, after nomalization and dimension reduction.
Here, we choose an intergration by `Seurat` so the individual normalization is kept and we can't correct biases (we will be able to estimate the impact of the biases on the final umap results).


### Dimensions and Clustering
#### UMAPs graph:
*Provided by the Grp_Norm_DimRed_Eval_GE step.*
<details>
  <summary>/mnt/beegfs/userdata/m_aglave/pipeline/single-cell/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/NO_INTEGRATED/sc5p_v2_hs_PBMC_Grp_keep/NORMKEPT/pca/clustree_SCT_pca/uMAPs/</summary>

  <details>
    <summary>sc5p_v2_hs_PBMC_Grp_keep_uMAPs_SCT_pca3_ALLres.png</summary>

  <p align="center"><img src="https://github.com/gustaveroussy/single-cell/blob/master/examples/complete_grouped_integrated_analysis_example_of_wiki/Results/GROUPED_ANALYSIS/NO_INTEGRATED/sc5p_v2_hs_PBMC_Grp_keep/NORMKEPT/pca/clustree_SCT_pca/uMAPs/sc5p_v2_hs_PBMC_Grp_keep_uMAPs_SCT_pca3_ALLres.png" title="sc5p_v2_hs_PBMC_Grp_keep_uMAPs_SCT_pca3_ALLres"></p>
  </details>

