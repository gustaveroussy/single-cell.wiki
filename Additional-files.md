Here is listed optional additional files for the pipeline.

## 1. The "markfile" for Clust_Markers_Annot_GE step

This file contains all the genes you want to plot on the umap.  
It is a excel file (.xslx), composed of 2 columns: the first contains the names of the genes and the second corresponds to the pathway or to the signature of the gene. 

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

You can put as many genes and have as many files as you want.

## 2. The "metadata" for all Gene Expression ("_GE") steps
This file contains all the metadata you want to add in the analysis. They will be added in the seurat object then in the cerebro object. This can be useful for regressing bias, doing custom differential analysis, integrating data or just see them on the umap thanks to cerebro.

Two kinds of .csv files are accepted:

* by cellular barcodes:  
The first column must be named "barcodes".

```
barcodes;Lab_orig;Days
AAACATACAACCAC-1;MOA;1
AAACATTGAGCTAC-1;ILIO5A;2
AAACATTGATCAGC-1;ILIO5A;2
AAACCGTGCTTCCG-1;MOA;3
AAACCGTGTATGCG-1;MOA;1
AAACGCACTGGTAC-1;ILIO5A;2
AAACGCTGACCAGT-1;MOA;3
AAACGCTGGTTCTT-1;MOA;1
...
```

* by orig.ident (i.e. sample name):  
The first column must be named "orig.ident".

```
orig.ident;tech;conditions
sample1_GE;10X;CTRL
sample2_GE;10X;COND
```

You can put as many files as you want. They will be processed in the order listed.  
Warning: if a column is present in several files, it will be overwritten.  
Warning: the metadata file must contain all the cellular barcodes (or orig.ident), present in the analyzed samples, but the metadata file can contain information on the non-analyzed samples.  