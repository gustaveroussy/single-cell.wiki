<br>
Do you have odd or unusual results? or are you just curious to see some very specific scenarios? You are in the right place!  
Here I list some of my observations during my various analysis projects.
<br>
<br>

## Not a threshold by emptyDrops
<p align="center">
  <img src="https://github.com/gustaveroussy/single-cell/blob/master/images/wiki_emptyDrops.png" title="wiki_emptyDrops">
</p>

EmptyDops does not set a threshold to filter empty droplets, but it will estimate background noise and eliminate all droplets that have this same expression profile.  
This is why we can see droplets considered as cells in the middle of empty droplets (see arrows): the droplets are interspersed.  

Note: the droplets are so superimposed in this type of representation that we cannot see the phenomenon every time. On the kneeplot, we can see more of a color gradient, although it is indeed several dots joined together.
<br>
<br>

## Large and small cells into the same sample
<p align="center">
  <img src="https://github.com/gustaveroussy/single-cell/blob/master/images/wiki_large_and_small_cells.png" title="wiki_large_and_small_cells">
</p>

The kneeplot takes the form of a triple knee: at the top the large cells, followed by a blur zone, then the small cells, then a second blur zone, then the empty droplets.
<p align="center">
  <img src="https://github.com/gustaveroussy/single-cell/blob/master/images/wiki_cellranger_kneeplot.png" title="wiki_cellranger_kneeplot">
</p>

Here, the example of a kneeplot with cellranger is prettier (you can see the knees better), but it identifies small cells as background noise and does not keep them.
Note: is not the same sample as before.
<br>
<br>

## emptyDrops does't work well
<p align="center">
  <img src="https://github.com/gustaveroussy/single-cell/blob/master/images/.png" title="">
</p>

Sometimes emptyDrops cannot isolate droplets with cells from empty droplets. If it filters too low, it does not matter because it is possible to filter on the number of UMIs in the next filtering step.  
On the other hand, emptyDrops must not eliminate cells (filter too high). To avoid this, the `emptydrops.retain` parameter can be used to keep all droplets above this threshold.
<p align="center">
  <img src="https://github.com/gustaveroussy/single-cell/blob/master/images/.png" title="">
</p>
<br>
<br>

## There are cells left with more than 15% mitochondrial RNA while I filtered them out at 15% (also works for ribosomal RNA, mechanical stress RNA, number of transcripts and number of genes)
<p align="center">
  <img src="https://github.com/gustaveroussy/single-cell/blob/master/images/wiki_threshold_percent_mt_15.png" title="wiki_threshold_percent_mt_15">
</p>

This is totally normal, because the genes are filtered out after the cells are filtered.  
So if the deleted genes are not mitochondrial genes, it can vary the percentage of mitochondrial genes in the remaining cells and make it exceed the threshold (since the percentage is a proportion).  
But this variation is very minimal (even imperceptible) when there are enough reads / genes because few genes will be deleted.  
Here, the are very few cells.
<br>
<br>

## Impact of empty droplets on umap
<p align="center">
  <img src="https://github.com/gustaveroussy/single-cell/blob/master/images/wiki_empty_droplets.png" title="wiki_empty_droplets">
</p>

Here the empty droplets (with ambient RNA) correspond to cluster 0.
Droplets contain ambient RNA shared with all other droplets, so this cluster is a bit similar to all other clusters, which is why it is centrally located and is very close to other clusters.
NB: the reverse is not true! A central cluster does not mean that these are empty droplets. It can be stem cells, which differentiate into all other clusters.
<br>
<br>

## Choose the right number of dimension
<p align="center">
  <img src="https://github.com/gustaveroussy/single-cell/blob/master/images/wiki_info_noise.png" title="wiki_info_noise">
</p>

Here there seems to be a trajectory with 29 dimensions, but it does not exist in 27 and 31 dimensions.
1) Either before 29 dimension, we didn't have enough information to reveal it, at 29, we have enough info, and from 31, we added too much noise and we lost it.
2) Either dimension 29 added noise which artificially created a trajectory, and the information added by dimension 31 surpasses the added noise and provides a consistent umap again.

To slice:
- either we expect a trajectory: we offer a version of the result with a trajectory to the biologist and he will check whether it is an artefact or not.
- either we do not expect a trajectory but it is present in other dimensions: we propose a result version with trajectory and a version without trajectory, and the biologist will check whether it is an artefact or a new discovery.
- either we do not expect a trajectory and it is not present anywhere else: it is undoubtedly an artefact and I do not take this trajectory into account.