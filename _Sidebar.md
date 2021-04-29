<img src="https://github.com/gustaveroussy/single-cell/blob/master/images/wiki_sidebar.png" width="250" title="wiki_sidebar" align="left" />

<br>

---

[**Home**](https://github.com/gustaveroussy/single-cell/wiki/Home)

[**Resources of the Theory of single cell RNA-seq**](https://github.com/gustaveroussy/single-cell/wiki/Theory-of-single-cell-RNA-seq)

<details>
   <summary><b>Pipeline details</b></summary>

  * [Pipeline Phylosophy](https://github.com/gustaveroussy/single-cell/wiki/Pipeline-philosophy#pipeline-philosophy)
  * [Names of samples](https://github.com/gustaveroussy/single-cell/wiki/Pipeline-philosophy#names-of-samples)
  * [Steps](https://github.com/gustaveroussy/single-cell/wiki/Steps-details)
    * [Alignment_countTable_GE](https://github.com/gustaveroussy/single-cell/wiki/Steps-details#alignment_counttable_ge)
    * [Droplets_QC_GE](https://github.com/gustaveroussy/single-cell/wiki/Steps-details#droplets_qc_ge)
    * [Filtering_GE](https://github.com/gustaveroussy/single-cell/wiki/Steps-details#filtering_ge)
    * [Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/Steps-details#norm_dimred_eval_ge)
    * [Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/Steps-details#clust_markers_annot_ge)
    * [Cerebro](https://github.com/gustaveroussy/single-cell/wiki/Steps-details#cerebro)
    * [Alignment_countTable_ADT](https://github.com/gustaveroussy/single-cell/wiki/Steps-details#alignment_counttable_adt)
    * [Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/Steps-details#adding_adt)
    * [Alignment_annotations_TCR_BCR](https://github.com/gustaveroussy/single-cell/wiki/Steps-details#alignment_annotations_tcr_bcr)
    * [Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/Steps-details#adding_tcr)
    * [Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/Steps-details#adding_bcr)
</details>

<details>
   <summary><b>Installation</b></summary>

  * [Flamingo](https://github.com/gustaveroussy/single-cell/wiki/Installation#installation-on-flamingo-the-grs-computing-cluster)  
  * [Local](https://github.com/gustaveroussy/single-cell/wiki/Installation#manual-installation-on-your-local-machine)
</details>

<details>
   <summary><b>Usage</b></summary>

  * [Flamingo](https://github.com/gustaveroussy/single-cell/wiki/Usage#usage-on-flamingo-the-grs-computing-cluster)
  * [Local](https://github.com/gustaveroussy/single-cell/wiki/Usage#usage-on-your-local-machine)
</details>

<details>
   <summary><b>Configuration</b></summary>

  * [Parameter file](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file)
    * [Steps](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#1-steps-choose-the-steps-to-run)
    * [Alignment_countTable_GE](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#alignment_counttable_ge)
    * [Droplets_QC_GE](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#droplets_qc_ge)
    * [Filtering_GE](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#filtering_ge)
    * [Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#norm_dimred_eval_ge)
    * [Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#clust_markers_annot_ge)
    * [Cerebro](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#cerebro)
    * [Alignment_countTable_ADT](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#alignment_counttable_adt)
    * [Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#adding_adt)
    * [Alignment_annotations_TCR_BCR](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#alignment_annotations_tcr_bcr)
    * [Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#adding_tcr)
    * [Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/Parameter-file#adding_bcr)
  * [Additional files](https://github.com/gustaveroussy/single-cell/wiki/Additional-files)
    * [Markfile](https://github.com/gustaveroussy/single-cell/wiki/Additional-files#1-the-markfile-for-clust_markers_annot_ge-step)
</details>


<details>
   <summary><b>Results help</b></summary>

  * [Arborescence of all results](https://github.com/gustaveroussy/single-cell/wiki/Arborescence-of-all-results)
    * [Analysis of individual samples](https://github.com/gustaveroussy/single-cell/wiki/Arborescence-of-all-results#analysis-of-individual-samples)
    * [Analysis of integrated/grouped samples](https://github.com/gustaveroussy/single-cell/wiki/Arborescence-of-all-results#analysis-of-integratedgrouped-samples)
  * [Observations and weird results](https://github.com/gustaveroussy/single-cell/wiki/Observations-and-weird-results)
</details>

<details>
   <summary><b>Complete Example of a school case</b></summary>

  * [The dataset](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-for-a-school-case#the-dataset)
  * [Preparation of the analysis](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-for-a-school-case#preparation-of-the-analysis)
    * [Make the ADT reference index](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-for-a-school-case#make-the-adt-reference-index)
    * [Make the Markfile](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-for-a-school-case#make-the-markfile-additional-files)
  * [Make the analysis](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-for-a-school-case#make-the-analysis)
    * [Alignments and Droplets Quality](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-for-a-school-case#1--make-the-configuration-parameter-file)
    * [Filtering and Identification of Doublets](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-for-a-school-case#2--make-the-configuration-parameter-file)
    * [Normalization, Dimension Reduction, Biases and Clustering Evaluation](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-for-a-school-case#3--make-the-configuration-parameter-file)
    * [Clustering, Marker Genes, Annotation, ADT, TCR, BCR and Cerebro](https://github.com/gustaveroussy/single-cell/wiki/Example-of-results-for-a-school-case#5--make-the-configuration-parameter-file)

</details>

<br>
