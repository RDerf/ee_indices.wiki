## Les paramètres d'entrée
1. La longitude et latitude

L'utilisateur doit inscrire les coordonnées longitude et latitude de l'endroit dont il souhaite obtenir la différence d'indice de végétation. Le format utilisé est le degré décimal.

2. La distance de buffer
Le script va chercher une zone d'étude à partir d'une zone tampon centrée sur les coordonnées inscrites à l'étape 1. Dans cette boîte, l'utilisateur inscrit une distance en mètre qui correspond au rayon du cercle de la zone tampon. Ce cercle est ensuite transformé en un carré dont les côtés font 2x la taille du rayon inscrit par l'utilisateur. 


3. La première et seconde date
Pour faire l'analyse de changement d'un indice de végétation, le script va chercher la moyenne de valeur des pixels de chaque image sur 10 jours après la 1ere date et la seconde date. Après avoir calculer la valeur de l'indice, on soustrait les valeurs de la 1ere date à la seconde. Ainsi, la 1ere date doit être plus ancienne que la 2e, et le format doit être aaaa-mm-jj

4.L'indice
Plusieurs indices spectraux sont disponible : 
### Normalized Difference Vegetation Index `NDVI`

`first_image = collection1.map(lambda img: img.normalizedDifference([bands1[1],bands1[2]]).rename(indice)).mean().clip(bounding_box)

 second_image = collection2.map(lambda img: img.normalizedDifference([bands2[1],bands2[2]]).rename(indice)).mean().clip(bounding_box)`

### Normalized Difference Water Index `NDWI`

`first_image = collection1.map(lambda img: img.normalizedDifference([bands1[0],bands1[1]]).rename(indice)).mean().clip(bounding_box)
 second_image = collection2.map(lambda img: img.normalizedDifference([bands2[0],bands2[1]]).rename(indice)).mean().clip(bounding_box)`

### Normalized Difference Drought Index `NDDI`

`first_image = collection1.map(lambda img: img.expression(
    '((NDWI - NDVI) / (NDWI + NDVI))', {
        'NDWI': img.normalizedDifference([bands1[1], bands1[2]]),
        'NDVI': img.normalizedDifference([bands1[0], bands1[1]])
    }).rename(indice)).mean().clip(bounding_box)


 second_image = collection2.map(lambda img: img.expression(
     '((NDWI - NDVI) / (NDWI + NDVI))', {
         'NDWI': img.normalizedDifference([bands2[1], bands2[2]]),
         'NDVI': img.normalizedDifference([bands2[0], bands2[1]])
     }).rename(indice)).mean().clip(bounding_box)`

### Soil-Adjusted Vegetation Index `SAVI`




### Enhanced Vegetation Index `EVI`



## Les paramètres de sortie