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
Make quality-control of reads and get the count matrix from fastq files.
### How:
The quality-control is done by fastqc and fastq-screen, and results are grouped by multiqc tool.
The alignment is made thanks to 


## Droplets_QC_GE
### Goal:

### How:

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

