Pour que le script puisse s'exécuter dans l'environnement QGIS, il est nécessaire d'installer des modules dans l'environnement python de QGIS, ce qui ne peut se faire au sein du script.

# Installation des prérequis

## Installer les modules python
Le logiciel QGIS fait parti d'une organisation parapluie du nom de OSGeo. En faisant parti de cette organisation, QGIS obtient de l'assistance au niveau de la gouvernance et du financement, en plus d'obtenir une certaine crédibilité en raison de la réputation de l'organisme. De plus, l'organisation offre un _installer_ Windows pour les projets SIG open-source du nom de OSGeo4W. Cet installateur garde une trace des dépendances de chaque projet installer sur une machine et évite la duplication des installations. En installant QGIS, l'utilisateur installe également le logiciel OSGeo4W Shell que l'on peut retrouver en recherchant son nom dans la barre de recherche Windows: 

L'installateur prend forme d'un invite de commande. Il prend racine dans le dossier dans lequel QGIS est installé.
![osgeo4w shell](https://github.com/user-attachments/assets/f3319ad0-79c3-45f6-b751-fe3eaf34c219)


Lee module nécessitant une installation préalable est `geemap`

La commande suivante permet d'installer Geemap dans l'environnement python de QGIS:
`pip install geemap`

## Installer le plugin Earth Engine 

### Télécharger le plugin
Pour télécharger le plugin, il faut accéder au répertoire de plugin dans qui se situe dans l'onglet `Extension` puis `Installer/Gérer les extensions`

![qgis_install_extension](https://github.com/user-attachments/assets/41f97ba2-f3c3-4701-87d4-f017293afd58)

Dans la barre de recherche, chercher le plugin Google Earth Engine puis cliquer sur `Installer l'extension`

![qgis_earth_engin_plugin](https://github.com/user-attachments/assets/999f1fbc-f878-4e23-a0cf-645962d6d767)

Après avoir installer le plugin, il faut s'authentifier puis identifier le projet Earth Engine au travers des onglets suivant:

![ee_plugin_signin](https://github.com/user-attachments/assets/d953de3f-faeb-41f7-b685-6ff122e9998b)

Si vous n'avez pas de compte Earth Engine ou de projet, vous pouvez en faire un sur ce [lien](https://code.earthengine.google.com/register)


## Ajout du script dans la toolbox

En suivant les indications sur l'image suivante, aller chercher l'emplacement ou le script est téléchargé sur votre machine. Le script sera automatiquement classé dans la toolbox en fonction des métadonnées
![qgis-addtoolnbox](https://github.com/user-attachments/assets/04825d97-3cfb-4aef-a92d-69bec598209c)

Le script devrait maintenant apparaitre dans la toolbox, sous l'onglet script : 

![toolbox_withscript](https://github.com/user-attachments/assets/4fa528e3-3115-437d-aef7-4aa151ddf03f)
