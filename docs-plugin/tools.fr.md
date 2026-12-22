# Outils

Aperçu de tous les outils TBk dans la boîte à outils de traitement de QGIS, organisés selon les groupes tels qu'ils y apparaissent. Au sein de **c**, **d** et **e**, les outils centraux sont en plus numérotés (`1`, `2`, `3`, …) — ce qui correspond à leur ordre typique dans le [workflow Generate BK](workflows.md).

## a — Main Workflows

Workflow complet prêt à l'emploi, qui exécute automatiquement les outils individuels dans le bon ordre. Dans le cas normal, il suffit d'utiliser directement cet outil plutôt que d'exécuter les étapes individuelles manuellement.

| Outil | Description |
| --- | --- |
| **Generate BK** | Workflow principal : génère la carte des peuplements finale à partir des rasters VHM/MG (MG optionnel) et d'un périmètre, y compris les densités locales et le projet QGIS. En option [par région](workflows.md#traitement-par-region) sur la base d'un champ d'attribut du périmètre, également en parallèle. Remplace l'ancien outil *Generate BK Regionwise*. Détails : voir [Workflows](workflows.md#phase-2-generate-bk). |

## b — Preprocessing

Prépare les données brutes pour obtenir les rasters d'entrée dont *Generate BK* a besoin.

| Outil | Description |
| --- | --- |
| **TBk prepare VHM (and MG)** | Traite le modèle de hauteur de végétation (VHM) et, en option, le raster de proportion de résineux (degré de mélange/MG) pour obtenir les entrées requises par *Generate BK* : `VHM_detail`, `VHM_10m`, `VHM_150cm`, `MG_10m`, `MG_10m_binary`. ⚠️ Sur la mise à l'échelle du degré de mélange (0–10'000 vs. 0–100, sens feuillus/résineux), voir l'[encadré d'attention dans Workflows](workflows.md#phase-1-preprocessing). Nouveautés depuis la 0.5.0 : voir [Workflows](workflows.md#nouveautes-apres-la-version-050). |

## c — Stand Delineation (Core)

L'algorithme central proprement dit : classification pixel par pixel à partir du modèle de hauteur de végétation, suivie d'une polygonisation.

| Outil | Description |
| --- | --- |
| **1 Delineate Stand** | Classification des peuplements à partir d'un raster de hauteur de végétation (généralement un raster de hauteur maximale 10×10m issu de LiDAR ou de corrélation d'images aériennes stéréoscopiques). Résultat : polygones de peuplements bruts, classifiés. |
| **2 Simplify and Clean** | Nettoie la classification brute : élimine **inconditionnellement** les polygones sous la surface minimale (toujours fusionnés avec le voisin partageant la plus longue limite commune, indépendamment de la similarité de hauteur) et simplifie les limites de peuplements selon la tolérance de simplification, en option avec un lissage supplémentaire. |

## d — Postprocessing Geometry

Post-traitement géométrique des peuplements classifiés.

| Outil | Description |
| --- | --- |
| **3 Merge similar neighbours** | Fusionne les petits peuplements avec un peuplement voisin de hauteur dominante (hdom) similaire — contrairement à *Simplify and Clean*, uniquement si les valeurs hdom sont similaires dans la tolérance ; les petits peuplements dissemblables restent inchangés. Itère jusqu'à ce qu'il n'y ait plus de candidats éligibles. |
| **3b Merge similar neighbours graph-based** | Alternative basée sur un graphe à *Merge similar neighbours* : construit un graphe de similarité (arêtes entre petits peuplements et voisins adjacents similaires) et résout les composantes connexes en une seule passe. Différence par rapport à l'approche itérative : une chaîne de petits peuplements entre deux grands peuplements similaires est fusionnée en une étape au lieu de plusieurs passes. |
| **4 Clip to perimeter and eliminate gaps** | Découpe le résultat selon le périmètre du projet et referme les éventuelles lacunes qui en résultent. |

## e — Postprocessing Attributes

Calcule et complète les attributs de contenu de la carte des peuplements.

| Outil | Description |
| --- | --- |
| **5 Calculate crown coverage** | Calcule le degré de couverture (DG) par peuplement à partir du VHM 150cm. |
| **6 Add coniferous proportion** | Ajoute la proportion de résineux (NH, en %) par peuplement à partir du raster de degré de mélange. |
| **Append stand attributes** | Ajoute d'autres attributs de peuplement (zone de végétation, station forestière) par jointure spatiale. |
| **Estimate hdom for existing stands** | Estime la hauteur dominante (hdom) à partir du VHM pour des limites de peuplements existantes qui n'ont pas été générées avec TBk. |
| **Calculate Dauerwald phase (DW_Phase)** | Ajoute la phase de conversion en forêt permanente selon Schütz (`DW_Phase`, `DW_Phase_abc`) à partir de hdom, NH, zone de végétation et degrés de couverture, sur demande directement dans le fichier d'entrée. Les peuplements sans NH utilisent les seuils valables pour les feuillus. |

## f — Additional Modules

Modules complémentaires optionnels, généralement appliqués **après** le workflow principal à une carte des peuplements déjà générée.

| Outil | Description |
| --- | --- |
| **TBk postprocess local density** | Détecte, au sein des polygones de peuplements, des zones de densité locale différente (classes de degré de couverture), p. ex. pour délimiter des sous-secteurs particulièrement denses ou clairsemés. Seuils en pourcentage et rayons de fenêtre configurables par classe ; les petits trous/éclats sont filtrés, avec un lissage optionnel (« buffer smoothing »). Avec les valeurs par défaut, fait déjà partie de *Generate BK*. |
| **TBk postprocess ddom SD estimate** | Estime le diamètre dominant à hauteur de poitrine (ddom) et, sur cette base, le stade de développement (SD) à partir de hdom, de la proportion de résineux (NH) et de la station forestière/qualité de station. Sans tableau (CSV) personnel, la correspondance station forestière → qualité de station du canton de Berne est utilisée. |
| **TBk postprocess V estimate** | Estime le volume sur pied à partir de hdom, du degré de couverture (DG) et de la proportion de résineux (NH). Le tableau de stratification (CSV) doit être fourni, il n'est pas inclus dans le plugin. |
| **TBk postprocess OS Change** | Calcule le changement de la strate supérieure entre deux états de carte TBk (évolution de la couche de degré de couverture, `dg_layer`). |
| **TBk WIS.2 Web prep export (KML)** | Prépare une carte des peuplements pour l'export vers WIS.2 Web. |
| **TBk WIS.2 Desktop export (XML)** | Exporte une carte des peuplements générée pour WIS.2 Desktop. WIS.2 exige un `div_id` numérique : les noms de région (texte) sont remplacés par des nombres lors de l'export, la correspondance figure comme avertissement dans le journal. Sans `div_id`, la valeur 1 est exportée. |
| **TBk WIS.2 Web import CSV** | Importe des données depuis un export CSV WIS.2 Web. |

!!! note "Non couvert dans cet aperçu"
    Les groupes **g Utility** (p. ex. création de projet/mise en page, fusion de plusieurs cartes des peuplements, jointure spatiale générique — y compris *Tree species from raster*, qui malgré son emplacement dans le code source à côté des outils d'attributs est classé côté interface sous Utility) et **y Legacy** (outils prédécesseurs d'avant la modularisation) ne font pas partie de cette première version de la documentation technique.
