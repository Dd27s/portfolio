# README

## 1. Données utilisées pour la réalisation du projet


Le tableau ci-dessous présente les différentes données utilisées pour la réalisation du projet, leurs sources ainsi que leurs caractéristiques.

| Donnée / Couche | Source / Fournisseur | Lien de téléchargement / Accès | Licence | Date de téléchargement | Résolution / Format |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MNT25 (Modèle Numérique de Terrain)** | Office fédéral de topographie (swisstopo) | [swisstopo](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Raster – 25 m |
| **Limites nationales de la Suisse** | Office fédéral de topographie (swisstopo) | [swissBOUNDARIES3D](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Vecteur – Polygones |
| **Limites cantonales** | Office fédéral de topographie (swisstopo) | [swissBOUNDARIES3D](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Vecteur – Polygones |
| **Relief léger** | Office fédéral de topographie (swisstopo) | Flux WMTS swisstopo | Données publiques | Octobre 2025 | Service cartographique WMTS |
| **Itinéraires de ski / randonnée** | swisstopo / SwissTLM3D ou portails spécialisés | [Sports de neige – swisstopo](https://www.swisstopo.admin.ch/fr/sports-de-neige-theme) | Données publiques | Octobre 2025 | Vecteur – Lignes |

## 2. Reproductibilité de l'analyse et réalisation de la carte

Cette section présente les différentes étapes permettant de reproduire l'analyse, d'obtenir les résultats du modèle et de réaliser la carte finale.

### 2.1. Création des fichiers nécessaires à la reproductibilité

- Création du notebook maître (`Notebook_Maitre.ipynb`), regroupant l'ensemble des traitements et des étapes de modélisation.
- Création du fichier `requirements.txt`, contenant les bibliothèques Python nécessaires à l'exécution du notebook.
- Organisation des données et des fichiers du projet dans une structure de dossiers commune.

### 2.2. Traitement des données et modélisation

- Ouvrir le notebook maître et suivre les différentes cellules dans leur ordre d'exécution.
- Charger les données brutes et effectuer les prétraitements géographiques nécessaires.
- Calculer les variables topographiques utilisées pour caractériser les itinéraires.
- Construire et entraîner le modèle de prédiction à partir des itinéraires disposant d'une cotation officielle.
- Évaluer les performances du modèle et réaliser les prédictions pour les itinéraires concernés.
- Exporter les résultats dans les couches géographiques nécessaires à la réalisation de la carte.

### 2.3. Réalisation de la carte dans QGIS

- Créer un nouveau projet QGIS et y ajouter les couches produites lors de l'analyse.
- Ajouter la couche `Result_itineraires_valais`.
- Dans les propriétés de la couche, sélectionner une symbologie de type **« Gradué »** ou **« Catégorisé »**, selon la structure de la table attributaire.
- Utiliser le champ `cotation_predite` pour représenter les itinéraires selon les classes de difficulté prédites.
- Réaliser la mise en page cartographique en respectant les standards cartographiques minimaux.

La carte finale doit comporter les éléments suivants :

- Un titre ;
- Une légende ;
- Une échelle ;
- Une orientation ;
- Les sources des données ;
- Le nom de l'auteur ;
- La date de réalisation.

### 2.4. Archivage et publication du projet

- Regrouper l'ensemble des données, scripts et fichiers utilisés dans un dossier unique.
- Empaqueter le projet complet au format ZIP afin de faciliter son partage et sa réutilisation.
- Mettre à disposition l'archive ZIP via un lien OneDrive.
- Publier les fichiers suivants sur GitHub :
  - Le fichier `README.md` ;
  - Le notebook maître ;
  - Le rapport final.

Cette organisation permet de documenter les données utilisées, de reproduire les traitements et de consulter les résultats de l'analyse. accessibles les informations relatives au projet.
- Ajouter également le lien OneDrive créé afin de permettre le téléchargement de l’ensemble des données et des fichiers nécessaires à la reproduction de l’analyse.
