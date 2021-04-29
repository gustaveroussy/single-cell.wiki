# Observations and weird results

Do you have odd or unusual results? or are you just curious to see some very specific scenarios? You are in the right place!  
Here I list some of my observations during my various analysis projects.


## There are cells left with more than 15% mitochondrial RNA while I filtered them out at 15% (also works for ribosomal RNA, mechanical stress RNA, number of transcripts and number of genes).

This is totally normal, because the genes are filtered out after the cells are filtered.
So if the deleted genes are not mitochondrial genes, it can vary the percentage of mitochondrial genes in the remaining cells and make it exceed the threshold (since the percentage is a proportion).
But this variation is very minimal (even imperceptible) when there are enough reads / genes because few genes will be deleted.

