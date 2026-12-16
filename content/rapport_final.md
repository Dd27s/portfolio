
# Rapport Final

## Modélisation prédictive de la difficulté des itinéraires de ski de randonnée dans le canton du Valais

###  1 Contexte et objectifs

La randonnée à ski est une activité de montagne dont la difficulté dépend de plusieurs caractéristiques topographiques et morphologiques. Dans les Alpes, les itinéraires présentent des profils variés, notamment en termes de pente, d'altitude, de longueur et de dénivelé. Leur difficulté est généralement décrite par une cotation officielle, permettant d'informer les pratiquants sur le niveau technique requis.

Ce projet porte sur les itinéraires de ski de randonnée du canton du Valais. Il vise à étudier dans quelle mesure leurs caractéristiques topographiques permettent d'expliquer et de prédire leur niveau de difficulté. pour ce faire des variables sont extraites à partir d'un modèle numérique de terrain (MNT) et d'un raster de pente, puis utilisées pour entraîner un modèle de classification.

La question de recherche est la suivante :

**Dans quelle mesure les caractéristiques topographiques des itinéraires de ski de randonnée permettent-elles d'expliquer et de prédire leur niveau de difficulté dans le canton du Valais, et avec quelle incertitude ?**

Deux hypothèses guident cette étude :

- **H1 :** les itinéraires présentant des cotations plus élevées sont généralement caractérisés par des dénivelés positifs et des longueurs plus importants, ainsi que par des pentes moyennes, maximales et au 95e percentile plus fortes.
- **H2 :** le modèle de classification permet de reproduire les grandes tendances des cotations officielles et qu'une amélioration reste possible avce dautre facteur non pris en compte ici. 

L'objectif final est d'évaluer les performances du modèle, de cartographier les cotations prédites et de quantifier l'incertitude associée.

###  2 Méthodologie

####  Géodonnées et variables

L'analyse repose principalement sur les données topographiques de swisstopo et sur les données vectorielles des itinéraires de ski de randonnée. Le modèle numérique de terrain MNT25 fournit les informations altitudinales, tandis que les limites administratives permettent de délimiter la zone d'étude. Les itinéraires est la donnée de base de l'analyse.

| Donnée / Couche | Source / Fournisseur | Lien de téléchargement / Accès | Licence | Date de téléchargement | Résolution / Format |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MNT25 (Modèle Numérique de Terrain)** | Office fédéral de topographie (swisstopo) | [swisstopo](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Raster – 25 m |
| **Limites nationales de la Suisse** | Office fédéral de topographie (swisstopo) | [swissBOUNDARIES3D](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Vecteur – Polygones |
| **Limites cantonales** | Office fédéral de topographie (swisstopo) | [swissBOUNDARIES3D](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Vecteur – Polygones |
| **Relief léger** | Office fédéral de topographie (swisstopo) | Flux WMTS swisstopo | Données publiques | Octobre 2025 | Service cartographique WMTS |
| **Itinéraires de ski / randonnée** | swisstopo / SwissTLM3D ou portails spécialisés | [swisstopo](https://www.swisstopo.admin.ch/fr/sports-de-neige-theme) | Données ouvertes / Recherche | Octobre 2025 | Vecteur – Lignes |

Les données sont exploitées dans le système de coordonnées suisse MN95 (EPSG:2056).

Sept variables explicatives sont utilisées : l'altitude de départ, l'altitude d'arrivée, la longueur de l'itinéraire dans le Valais, le dénivelé positif cumulé, la pente moyenne, la pente maximale et le 95e percentile de la pente.

La variable à expliquer correspond à la cotation officielle de difficulté, regroupée en cinq classes : F (facile), PD (peu difficile), AD (assez difficile), D (difficile) et TD (très difficile). Pour réaliser cette classification, un modèle **Random Forest (forêt aléatoire)** est utilisé afin de prédire la cotation des itinéraires à partir de leurs caractéristiques topographiques.

####  Chaîne de pré-traitement

Les géotraitements sont réalisés à l'aide de Python (GeoPandas, Rasterio et NumPy) et de QGIS (GDAL).

La première étape consiste à extraire la limite du canton du Valais à partir des limites cantonales disponibles dans le GeoPackage source. Cette géométrie définit le domaine d'étude et sert de référence aux traitements suivants.

Les itinéraires de ski de randonnée sont ensuite sélectionnés sur la base de leur intersection avec le canton. Leurs géométries originales sont conservées intégralement, même lorsqu'elles dépassent les limites cantonales. Le MNT est quant à lui découpé selon les limites du Valais afin de limiter son emprise spatiale.

À partir du MNT découpé, un raster de pente est calculé avec l'outil « Pente » de QGIS (GDAL). L'inclinaison du terrain est exprimée en degrés et enregistrée au format GeoTIFF. Ce raster permet notamment de calculer la pente moyenne, la pente maximale et le 95e percentile de la pente pour chaque itinéraire.

Enfin, les données sont harmonisées dans le système de coordonnées EPSG:2056 enregistrée, puis préparées pour l'extraction des variables topographiques. Celles-ci sont ensuite regroupées dans un tableau d'analyse, qui servira de base à l'entraînement du modèle de classification.

![Géotraitement](./img/geotraitement.jpg)

###  3 Résultat (voir Notebook maître)

#### Performances du modèle et analyse des erreurs 

Le modèle Random Forest est évalué sur un jeu de test composé de 114 itinéraires. Il obtient une accuracy de **58,8 %**, avec 67 prédictions correctes contre 47 incorrectes. Le F1-score macro de **0,316** révèle toutefois des performances limitées lorsque les cinq classes de difficulté sont considérées de manière équivalente. La précision macro de **0,434** et la sensibilité macro de **0,306** montrent également que les performances du modèle varient selon les classes.

L'erreur absolue moyenne est de **0,45 niveau de difficulté**, ce qui montre un écart moyen relativement faible entre les cotations réelles et prédites. Lorsque le modèle se trompe, il a généralement tendance à attribuer une cotation située à un seul niveau de difficulté de la cotation réelle. Il confond donc principalement des classes voisines et se trompe de peu.

Ces résultats montrent que le modèle parvient à retrouver certaines tendances générales de difficulté, mais peine encore à reproduire précisément les cotations officielles. Les caractéristiques topographiques utilisées ne suffisent donc pas à expliquer l'ensemble des différences de difficulté entre les itinéraires. il y. acertainemnt dautre facteur a prendre en compte pour affiner la prédiction.

![Carte prediction](./img/carte_itineraires_predits.png)

#### Prédiction conforme et incertitude des résultats

La méthode de prédiction conforme LAC (*Least Ambiguous Classifier*), appliquée avec un risque de 10 %, vise une couverture de 90 %. Le seuil de non-conformité obtenu est de **0,8420**. La couverture observée atteint **90,4 %**, ce qui est très proche de l'objectif fixé.

La répartition des ensembles prédictifs montre que **84 itinéraires possèdent deux classes plausibles**, 22 en possèdent trois et 8 présentent une seule classe plausible. Ainsi, dans la majorité des cas, le modèle propose encore deux cotations possibles plutôt qu'une seule.

De nouveua ici la prédiction conforme met donc en évidence une incertitude qui subsiste dans les résultats. La Random Forest parvient à retrouver la tendance générale de difficulté des itinéraires à partir de leurs caractéristiques topographiques. Toutefois, certaines informations semblent manquer pour permettre de distinguer plus précisément les différentes classes et passer plus souvent d'une prédiction comportant deux possibilités à une seule.

(voir Notebook maître pour plus de détails et graphique)

**Il serait donc intéressant d'affiner le modèle en intégrant de nouvelles variables explicatives**, telles que la technicité du terrain, l'exposition, la présence de passages rocheux ou encore les caractéristiques locales du relief.

La résolution du modèle numérique de terrain (MNT), de 25 mètres, constitue également une limite. Dans certains passages escarpés ou présentant un relief très accidenté, cette résolution peut ne pas représenter suffisamment précisément la topographie réelle. Le calcul de la pente peut alors être approximatif et ne pas refléter certaines difficultés locales de l'itinéraire ou contraire il peut également accentuer artificiellement certaines valeurs de pente et ainsi surevaluer la difficulté. 

Par ailleurs, le modèle a été entraîné sur un échantillon relativement restreint de 566 itinéraires cotés. Il serait donc intéressant d'étendre cette approche à l'ensemble des itinéraires de randonnée à ski de Suisse afin de disposer d'un nombre beaucoup plus important de données pour l'entraînement. Cela permettrait d'améliorer la représentativité de l'échantillon et potentiellement les capacités de prédiction du modèle.

Ces améliorations pourraient permettre de mieux différencier les niveaux de difficulté, de réduire l'incertitude des prédictions et d'améliorer la reproduction des cotations officielles.



###  4 Données et métadonnées

Le projet est organisé dans un dossier regroupant les données géographiques, les résultats des traitements et les scripts nécessaires à la reproduction de l'analyse. Il comprend notamment un GeoPackage contenant les couches vectorielles, les rasters au format GeoTIFF, le notebook Python maître, un fichier README décrivant les étapes d'exécution. 

Le GeoPackage contient notamment la couche `result_itineraire_valais`, qui regroupe les itinéraires du canton du Valais et leurs cotations prédites par le modèle. Elle constitue la principale couche de résultats pour la visualisation cartographique des prédictions.

Le projet complet est empaqueté au format ZIP et mis à disposition en téléchargement sur [OneDrive](https://unils-my.sharepoint.com/:u:/g/personal/andre_denis_unil_ch/IQA89zqbF2agSZgfIoWWBlaiAWYScDQ-u5v2-Uul_Lb7X_Q?e=WnA7MB). La reproduction de l’ensemble des résultats et des éléments évoqués ci-dessus est possible en suivant les instructions du fichier README et du notebook. Cette organisation vise à respecter les principes FAIR, en facilitant la recherche, l’accessibilité, l’interopérabilité et la réutilisation des données et des traitements.
