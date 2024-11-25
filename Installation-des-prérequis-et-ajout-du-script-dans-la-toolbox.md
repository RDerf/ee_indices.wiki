Pour que le script puisse s'exécuter dans l'environnement QGIS, il est nécessaire d'installer des modules dans l'environnement python de QGIS, ce qui ne peut se faire au sein du script.

# Installation des prérequis

## Installer les modules python
Le logiciel QGIS fait parti d'une organisation parapluie du nom de OSGeo. En faisant parti de cette organisation, QGIS obtient de l'assistance au niveau de la gouvernance et du financement, en plus d'obtenir une certaine crédibilité en raison de la réputation de l'organisme. De plus, l'organisation offre une installer Windows pour les projets SIG open-source du nom de OSGeo4W. Cet installateur garde une trace des dépendances de chaque projet installer sur une machine et évite la duplication des installations. En installant QGIS, l'utilisateur installe également le logiciel OSGeo4W Shell : 

L'installateur prend forme d'un invite de commande. Il prend racine dans le dossier dans lequel QGIS est installer.
![osgeo4w shell](https://github.com/user-attachments/assets/f3319ad0-79c3-45f6-b751-fe3eaf34c219)


Les modules nécessitant une installation préalable sont `ee` (Earth Engine Python API) et `geemap`.
On peut les installer dans l'invite de commande OSGeo4W par la commande suivante : 

`pip install ee geemap## `

## Installer le plugin Earth Engine 

### Télécharger le plugin