## README
### 1. Données utilisées pour la réalisation du projet
| Donnée / Couche | Source / Fournisseur | Lien de téléchargement / Accès | Licence | Date de téléchargement | Résolution / Format |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MNT25 (Modèle Numérique de Terrain)** | Office fédéral de topographie (swisstopo) | [swisstopo](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Raster – 25 m |
| **Limites nationales de la Suisse** | Office fédéral de topographie (swisstopo) | [swissBOUNDARIES3D](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Vecteur – Polygones |
| **Limites cantonales** | Office fédéral de topographie (swisstopo) | [swissBOUNDARIES3D](https://www.swisstopo.admin.ch) | Open Government Data (OGD) | Octobre 2025 | Vecteur – Polygones |
| **Relief léger** | Office fédéral de topographie (swisstopo) | Flux WMTS swisstopo | Données publiques | Octobre 2025 | Service cartographique WMTS |
| **Itinéraires de ski / randonnée** | swisstopo / SwissTLM3D ou portails spécialisés | [swisstopo](https://www.swisstopo.admin.ch/fr/sports-de-neige-theme) | Données publique | Octobre 2025 | Vecteur – Lignes |.

### 2.Reproductibilité de l’analyse et réalisation de la carte

**####Création des fichiers nécessaires à la reproductibilité**

- Création du notebook maître et du fichier `requirements.txt` afin de garantir la reproductibilité de l’analyse.

**####Traitement des données et modélisation**

- Suivre les étapes du notebook maître afin de transformer les données brutes, de construire et d’entraîner le modèle, puis d’effectuer les prédictions nécessaires à la réalisation de la carte.

**####Réalisation de la carte dans QGIS**

- Créer un nouveau projet QGIS et y ajouter les couches modifiées, qui serviront de base à la réalisation de la carte.
- Ajouter la couche `Result_itineraires_valais`.
- Dans les propriétés de la couche, sélectionner une symbologie de type « Gradué » ou « Catégorisé », selon la structure de la table attributaire, en utilisant le champ `cotation_predite`.
- Représenter les itinéraires selon les classes de cotation prédites.
- Réaliser une carte thématique en respectant les standards cartographiques minimaux. Celle-ci doit comporter :
  - Un titre ;
  - Une légende ;
  - Une échelle ;
  - Une orientation ;
  - Les sources des données ;
  - Le nom de l’auteur ;
  - La date de réalisation.

**####Archivage et publication du projet**

- Regrouper l’ensemble des données et des fichiers utilisés dans un dossier unique.
- Empaqueter le projet complet au format ZIP et le mettre à disposition via un lien OneDrive.
- Publier le fichier README, le notebook maître et le rapport final sur GitHub afin de rendre accessibles les informations relatives au projet.
- Ajouter également le lien OneDrive créé afin de permettre le téléchargement de l’ensemble des données et des fichiers nécessaires à la reproduction de l’analyse.
