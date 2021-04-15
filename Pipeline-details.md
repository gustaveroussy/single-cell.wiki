Here will be explained the different stages of the pipeline

## Names of samples:
To help distinguish between different types of data easier, a tag is added as a suffix to the name of the samples:
* "_GE": for Gene Expressions
* "_ADT": for Antibody-Derived Tags (Cell Surface Proteins corresponding to the CITE-seq part)
* "_TCR": for T cell receptor expression
* "_BCR": for B cell receptor expression

If these tag are already at the end of your sample, they will not be added.

## Alignment_countTable_GE
### Goal:
Make quality control of reads and get the count matrix from fastq files.
### How:
* <u>Reads quality control:</u>  
Reads quality control is performed using fastqc and assignment to the expected genome species evaluated with fastq-screen. The results are grouped by multiqc.  
* <u>Pseudo-mapping and quantification:</u>  
Reads are pseudo-mapped to the reference setting (`kindex.ge` and `tr2g.file.ge` paramters) with kallisto using its «bus» subcommand and parameters corresponding to the 10X Chromium scRNA-Seq chemistry set (`sctech` parameter).  
Barcode correction using whitelist provided by the manufacturer (10X Genomics) and gene-based reads quantification are performed with BUStools.

## Droplets_QC_GE
### Goal:
Remove empty droplets and get some statistics on quality droplets.
### How:
* <u>Count matrix loading:</u>  
Cell barcodes by genes count table is loaded in R using the BUSpaRse package.  
* <u>Remove empty droplets:</u>  
To call real cells from empty droplets, we use the emptyDrops() function from the dropletUtils package, which assesses whether the RNA content associated with a cell barcode is significantly distinct from the ambient background RNA present within each sample. Barcodes with p-value < `emptydrops.fdr` parameter (Benjamini–Hochberg-corrected) were considered as legitimate cells for further analysis.  
Kneeplot and saturation plot are generated during this step.  
emptyDrops() is applied if the number of droplets is > `droplets.limit` parameter.  
`emptydrops.retain` parameter is used if emptyDrops() fails, to consider all droplets with a number of UMI above this value as a cell.
* <u>Translate ENG to Gene Symbol:</u>  
The provided references are under ENG code, so the translation to Gene Symbol is required. This translation can be made by the `translation` (set to `TRUE`) and the `translation.file`.
* <u>Statistics on quality cells:</u>  
Here is determined several statistic on the cells:
    * number of UMIs (transcripts),
    * number of genes (features),
    * percentages of transcripts: mitochondrial, ribosomal and mecanic stress transcripts.

The histogramm of cell frequencies is generated during this step.  
The parameters `pcmito.min`, `pcmito.max`, `pcribo.min`, `pcribo.max`, `min.features`, `min.counts`, `min.cells` allow to ESTIMATE the filtering next step.
* <u>`species` parameter:</u>  
The `species` parameter is very important because it allows to automatically define the translation files and the gene list files (`mt.genes.file`, `crb.genes.file` and `str.genes.file` for this step, and `cc.seurat.file` and `cc.cyclone.file` for the Filtering next step).

## Filtering_GE
### Goal:

### How:

## Norm_DimRed_Eval_GE
### Goal:

### How:

## Clust_Markers_Annot_GE
### Goal:

### How:

## Cerebro
### Goal:

### How:

## Alignment_countTable_ADT
### Goal:

### How:

## Adding_ADT
### Goal:

### How:

## Alignment_annotations_TCR_BCR
### Goal:

### How:

## Adding_TCR
### Goal:

### How:

## Adding_BCR
### Goal:

### How:

