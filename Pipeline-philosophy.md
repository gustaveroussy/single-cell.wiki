## Pipeline philosophy:
L'analyse de données single-cell ne peut pas se réaliser par un pipeline one shot. En effet les différents paramètres à utiliser tout au long du pipeline dépendent fortement de la qualité des données et de la variabilité biologique dû au type de tissu étudié. Il sont donc à estimer en fonction des étapes précédentes. Par exemple, pour les seuils de filtres des droplets de mauvaises qualité ou des droplets vides, il faut étudier la qualité des droplets de l'échantillon.
Ainsi, il y a de nombreuses interruptions au court du pipeline qui doivent être faite, matérialisée par des étapes: 

## Names of samples:
To help distinguish between different types of data easier, a tag is added as a suffix to the name of the samples:
* "_GE": for Gene Expressions
* "_ADT": for Antibody-Derived Tags (Cell Surface Proteins corresponding to the CITE-seq part)
* "_TCR": for T cell receptor expression
* "_BCR": for B cell receptor expression

If the tag is already at the end of your sample, it will not be added.