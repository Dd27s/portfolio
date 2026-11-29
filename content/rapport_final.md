
# Rapport final

## Modélisation prédictive de la difficulté des itinéraires de ski de randonnée dans le canton du Valais

###  1 Contexte et objectifs

La randonnée à ski est une activité de montagne dont la difficulté dépend de plusieurs caractéristiques topographiques et morphologiques. Dans les Alpes, les itinéraires présentent des profils variés, notamment en termes de pente, d'altitude, de longueur et de dénivelé. Leur difficulté est généralement décrite par une cotation officielle, permettant d'informer les pratiquants sur le niveau technique requis.

Ce projet porte sur les itinéraires de ski de randonnée du canton du Valais. Il vise à étudier dans quelle mesure leurs caractéristiques topographiques permettent d'expliquer et de prédire leur niveau de difficulté. Pour cela, des variables morphométriques sont extraites à partir d'un modèle numérique de terrain (MNT) et d'un raster de pente, puis utilisées pour entraîner un modèle de classification multiclasse. Une analyse complémentaire par prédiction conforme permet également d'estimer l'incertitude associée aux prédictions.

La question de recherche est la suivante :

**Dans quelle mesure les caractéristiques topographiques des itinéraires de ski de randonnée permettent-elles d'expliquer et de prédire leur niveau de difficulté dans le canton du Valais, et avec quelle incertitude ?**

Deux hypothèses guident cette étude :

- **H1 :** les itinéraires présentant des cotations plus élevées sont généralement caractérisés par des dénivelés positifs et des longueurs plus importants, ainsi que par des pentes moyennes, maximales et au 95e percentile plus fortes.
- **H2 :** le modèle de classification permet de reproduire les grandes tendances des cotations officielles. Toutefois, l'incertitude des prédictions augmente pour les itinéraires présentant des profils topographiques atypiques, notamment en raison de facteurs non intégrés au modèle, tels que l'exposition ou les difficultés techniques et alpines.

L'objectif final est d'évaluer les performances du modèle, de cartographier les cotations prédites et de quantifier l'incertitude associée.

###  2 Méthodologie

####  Géodonnées et variables

L'analyse repose principalement sur les données topographiques de swisstopo et sur les données vectorielles des itinéraires de ski de randonnée. Le modèle numérique de terrain MNT25 fournit les informations altitudinales, tandis que les limites administratives permettent de délimiter la zone d'étude. Les itinéraires constituent la donnée de base de l'analyse.

| Donnée / Couche | Source / Fournisseur | Lien de téléchargement / Accès | Licence | Date de téléchargement | Résolution / Format |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MNT25 (Modèle Numérique de Terrain)** | Office fédéral de topographie (swisstopo) | [swisstopo](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Raster – 25 m |
| **Limites nationales de la Suisse** | Office fédéral de topographie (swisstopo) | [swissBOUNDARIES3D](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Vecteur – Polygones |
| **Limites cantonales** | Office fédéral de topographie (swisstopo) | [swissBOUNDARIES3D](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Vecteur – Polygones |
| **Relief léger** | Office fédéral de topographie (swisstopo) | Flux WMTS swisstopo | Données publiques | Octobre 2025 | Service cartographique WMTS |
| **Itinéraires de ski / randonnée** | swisstopo / SwissTLM3D ou portails spécialisés | [swisstopo](https://www.swisstopo.admin.ch/fr/sports-de-neige-theme) | Données ouvertes / Recherche | Octobre 2025 | Vecteur – Lignes |

Les données sont exploitées dans le système de coordonnées suisse MN95 (EPSG:2056).

Sept variables explicatives sont utilisées : l'altitude de départ, l'altitude d'arrivée, la longueur de l'itinéraire dans le Valais, le dénivelé positif cumulé, la pente moyenne, la pente maximale et le 95e percentile de la pente.

La variable à expliquer correspond à la cotation officielle de difficulté, regroupée en cinq classes : F (facile), PD (peu difficile), AD (assez difficile), D (difficile) et TD (très difficile). Le problème est ainsi formulé comme une classification multiclasse.

####  Chaîne de pré-traitement

Les géotraitements sont réalisés à l'aide de Python (GeoPandas, Rasterio et NumPy) et de QGIS (GDAL).

La première étape consiste à extraire la limite du canton du Valais à partir des limites cantonales disponibles dans le GeoPackage source. Cette géométrie définit le domaine d'étude et sert de référence aux traitements suivants.

Les itinéraires de ski de randonnée sont ensuite sélectionnés sur la base de leur intersection avec le canton. Leurs géométries originales sont conservées intégralement, même lorsqu'elles dépassent les limites cantonales. Le MNT est quant à lui découpé selon les limites du Valais afin de limiter son emprise spatiale.

À partir du MNT découpé, un raster de pente est calculé avec l'outil « Pente » de QGIS (GDAL). L'inclinaison du terrain est exprimée en degrés et enregistrée au format GeoTIFF. Ce raster permet notamment de calculer la pente moyenne, la pente maximale et le 95e percentile de la pente pour chaque itinéraire.

Enfin, les données sont harmonisées dans le système de coordonnées EPSG:2056 et préparées pour l'extraction des variables topographiques et la construction du tableau d'analyse.

**Figure 1 –** Schéma de la chaîne de pré-traitement : données sources → extraction du Valais → sélection des itinéraires → découpage du MNT → calcul du raster de pente → extraction des variables topographiques.

###  3 Résultats

![Carte des itinéraires](./img/carte_itineraires_predits.png)

*Figure 1 : Carte final des itinéraires prédits avec le modèle.*

####  Performances du modèle et analyse des erreurs

Le modèle de régression logistique ordinale est évalué sur un jeu de test composé de 114 itinéraires. Il obtient une accuracy de **51,8 %**, avec 59 prédictions correctes contre 55 incorrectes. Le F1-score macro de **0,22** révèle toutefois des performances limitées lorsque les cinq classes de difficulté sont considérées de manière équivalente. Le Kappa pondéré de **0,30** indique également un accord limité entre les cotations officielles et les prédictions, en tenant compte de l'ordre des catégories.

L'erreur absolue moyenne est de **0,51 niveau de difficulté**, ce qui indique un écart moyen relativement faible entre les cotations réelles et prédites. Les erreurs concernent principalement des classes voisines, notamment entre PD et AD.

Ces résultats montrent que le modèle identifie certaines tendances générales, mais peine à reproduire précisément les cotations officielles. Les caractéristiques topographiques ne suffisent donc pas à expliquer l'ensemble des différences de difficulté entre les itinéraires. D'autres facteurs, tels que l'exposition, les conditions du terrain et les difficultés techniques ou alpines, peuvent également intervenir.

Les résultats montrent aussi que la pente au 95e percentile (pente_p95) présente le coefficient positif le plus élevé. Elle est donc une variable fortement associée à la cotation des itinéraires. Toutefois, l'analyse par permutation identifie l'altitude d'arrivée (altitude_arrivee) comme la variable contribuant le plus à la performance prédictive du modèle, suivie de l'altitude de départ.

Le dénivelé positif et les autres variables de pente présentent une importance plus faible. Ces résultats suggèrent que la difficulté des itinéraires dépend de plusieurs caractéristiques topographiques, notamment de la pente et de l'altitude.

####  Prédiction conforme et incertitude des résultats

La méthode de prédiction conforme LAC (*Least Ambiguous Classifier*), appliquée avec un risque de 10 %, vise une couverture de 90 %. Le seuil de non-conformité obtenu est de **0,8739**. La couverture observée atteint **91,2 %**, ce qui est proche de l'objectif fixé.

La répartition des ensembles prédictifs montre que 89 itinéraires possèdent deux classes plausibles et 25 en possèdent trois. Aucun itinéraire ne présente une seule classe plausible. Ainsi, malgré une couverture satisfaisante, le modèle ne permet pas d'identifier une cotation unique avec le niveau de couverture retenu.

La prédiction conforme met donc en évidence une incertitude importante dans les résultats. Les caractéristiques topographiques permettent de proposer plusieurs niveaux de difficulté plausibles, mais ne suffisent pas toujours à déterminer précisément la cotation officielle. **Il serait donc nécessaire d'affiner le modèle en intégrant davantage de données et de nouvelles variables explicatives**, telles que la technicité du terrain, l'exposition, la présence de passages rocheux ou encore les caractéristiques locales du relief. Ces informations pourraient permettre de mieux différencier les niveaux de difficulté et d'améliorer la précision des prédictions.


###  4 Données et métadonnées

Le projet est organisé dans un dossier regroupant les données géographiques, les résultats des traitements et les scripts nécessaires à la reproduction de l'analyse. Il comprend notamment un GeoPackage contenant les couches vectorielles, les rasters au format GeoTIFF, le notebook Python maître, un fichier README décrivant les étapes d'exécution. 

Le GeoPackage contient notamment la couche `result_itineraire_valais`, qui regroupe les itinéraires du canton du Valais et leurs cotations prédites par le modèle. Elle constitue la principale couche de résultats pour la visualisation cartographique des prédictions.

Le projet complet est empaqueté au format ZIP et mis à disposition en téléchargement sur OneDrive. Cette organisation vise à respecter les principes FAIR en facilitant la recherche, l'accès, l'interopérabilité et la réutilisation des données et des traitements.

**Lien de téléchargement du projet :** [Télécharger le projet complet (OneDrive)](À compléter avec le lien de partage).
