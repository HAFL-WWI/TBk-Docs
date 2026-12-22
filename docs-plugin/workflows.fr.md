# Workflows

## Déroulement de base

Une exécution complète de TBk comprend deux phases :

```mermaid
flowchart LR
    A["b Preprocessing<br/>TBk prepare VHM (and MG)"] --> B["a Main Workflows<br/>Generate BK"]
    B --> C["f Additional Modules<br/>(optionnel, selon besoin)"]
```

1. **Preprocessing** (groupe b) — mettre une fois les données brutes (VHM, éventuellement degré de mélange) dans la forme requise par TBk.
2. **Generate BK** (groupe a) — le workflow principal proprement dit, génère la carte des peuplements.
3. **Additional Modules** (groupe f, optionnel) — analyses complémentaires sur la base de la carte des peuplements terminée.

## Phase 1 — Preprocessing

Outil : **TBk prepare VHM (and MG)** ([détails](tools.md#b-preprocessing))

Données d'entrée (voir aussi [Données](datensaetze.md)) :

- Modèle de hauteur de végétation (VHM), résolution ≤ 1.5 m
- Raster de degré de mélange (MG, optionnel) : proportion de résineux en %
- Périmètre (masque) pour le découpage

!!! warning "Attention : mise à l'échelle du degré de mélange (MG)"
    L'outil de prétraitement attend par défaut le degré de mélange avec des valeurs **0–10'000** (valeur par défaut du degré de mélange LFI), où 10'000 correspond à une proportion de résineux de 100.00 %. Ceci est contrôlé par le paramètre avancé **« Rescale Forest mixture degree values »** (valeur par défaut : `100`).

    - Si le raster d'entrée contient déjà des valeurs **0–100** : mettre le facteur de `100` à `1` (pas de mise à l'échelle).
    - Si le raster d'entrée indique plutôt la proportion de **feuillus** (100 = 100 % feuillus / 0 % résineux) au lieu de la proportion de résineux : inverser le raster au préalable avec `100 − valeur du raster` avant de l'utiliser comme entrée.

Génère les quatre rasters d'entrée pour le workflow principal : `VHM_10m.tif`, `VHM_150cm.tif`, `MG_10m.tif`, `MG_10m_binary.tif` (les deux fichiers MG uniquement si un raster de degré de mélange a été indiqué).

Si l'outil est exécuté plusieurs fois, il tente de supprimer automatiquement les fichiers de sortie déjà existants (l'écrasement n'est pas possible) — cela ne fonctionne pas de manière fiable si un fichier est encore ouvert ailleurs. En cas de doute, le supprimer manuellement au préalable ou choisir un autre emplacement/nom de sortie.

### Nouveautés après la version 0.5.0

!!! info "Pas encore dans la version publiée 0.5.0"
    Les points suivants sont réalisés dans la branche `dev/main` et seront inclus dans la prochaine version.

- **Même système de coordonnées requis** : le VHM, le degré de mélange et le masque doivent avoir le même système de coordonnées, sinon l'outil s'arrête avec un message.
- **Rasters virtuels** : le VHM et le degré de mélange peuvent aussi être fournis en `.vrt`, p. ex. pour des données en tuiles.
- **Masque** : l'option « Entités sélectionnées uniquement », les couches filtrées et les couches temporaires fonctionnent aussi comme masque.
- **Fichiers ouverts** : si un fichier de sortie existant est encore ouvert dans QGIS ou un autre programme, un message clair s'affiche.
- **Annuler** arrête l'outil après l'étape en cours. Les fichiers du dossier de sortie sont alors incomplets.

Nouveaux paramètres avancés :

- **Clip VHM by extent of mask** (par défaut : activé) — découpe d'abord le VHM selon l'étendue du masque. Le gain de temps est important si le VHM est nettement plus grand que le masque. Si les deux ont à peu près la même étendue, désactiver l'option peut être plus rapide.
- **Subfolder for the outputs** (par défaut : vide) — enregistre les sorties dans un sous-dossier du dossier de sortie, p. ex. `base_data_preprocessed`.
- **Replacement of VHM NoData with 0** (par défaut : désactivé) — remplace les NoData du VHM par 0 ; si le VHM est masqué, uniquement à l'intérieur du masque.
- **Value for replacement of forest mixture degree NoData** (par défaut : vide) — proportion de résineux en % (0–100) utilisée à la place des NoData du degré de mélange.

!!! warning "NoData dans le degré de mélange"
    Sans valeur de remplacement, la mise à l'échelle (facteur différent de `1`, donc aussi avec la valeur par défaut `100`) transforme les pixels NoData en 0, c.-à-d. 100 % feuillus. Avec le facteur `1`, ils restent NoData.

Pour vos propres scripts : le facteur d'échelle s'appelle désormais `mg_rescale_factor` (dans la 0.5.0, par erreur, `100`).

## Phase 2 — Generate BK

Outil : **Generate BK** ([détails](tools.md#a-main-workflows)) enchaîne automatiquement les étapes suivantes :

1. **Delineate Stand** (c) — classification pixel par pixel → limites de peuplements brutes, polygonisées
2. **Simplify and Clean** (c) — éliminer les petits peuplements, simplifier la géométrie
3. **Clip to Perimeter and Eliminate Gaps** (d) — découper selon le périmètre du projet, refermer les lacunes
4. **Merge Similar Neighbours** (d) — fusionner les peuplements voisins de hauteur dominante (hdom) similaire
5. **Calculate Crown Coverage** (e) — degré de couverture (DG) par peuplement à partir du VHM 150cm
6. **Add Coniferous Proportion** (e) — proportion de résineux (NH, %) à partir du raster de degré de mélange
7. **Hdom diff** (g, interne) — raster de différence entre hdom et VHM (`bk_process/diff_hdom_vhm.tif`)
8. **Append Stand Attributes** (e) — jointure spatiale : zone de végétation, station forestière ; puis nettoyage des champs → `TBk_Bestandeskarte.gpkg`
9. **Create TBk Project** (g, interne) — génère `TBk_Project.qgz` pour la visualisation
10. **Local Density** (f) — zones de densité locale différente → `local_densities/`

Entrées : les rasters de la phase 1 (MG optionnel) ainsi que le périmètre du projet. Un dossier de sortie doit être indiqué (voir [Utilisation](anwendung.md#emplacement-de-la-sortie)).

Options importantes de la boîte de dialogue :

- **Region field in the perimeter layer** (optionnel) — traitement par région, voir [ci-dessous](#traitement-par-region)
- **Calculate local densities** (par défaut : activé) — exécute en plus l'analyse de densité locale (peut prendre nettement plus de temps selon la taille du périmètre, à désactiver si elle n'est pas nécessaire)

Parmi les paramètres avancés :

- **Create subfolder with timestamp** (par défaut : activé) — crée un sous-dossier `{YYYYMMDD-HHMM}`
- **Calculate hdom/VHM difference raster** (par défaut : activé) — étape 7
- **Additional smoothing of stand boundaries** (par défaut : désactivé) — lisse les limites de peuplements en plus de la simplification

Les exécutions interrompues peuvent être [reprises](anwendung.md#reprendre-une-execution-interrompue).

### Sans degré de mélange (MG)

Les deux rasters MG sont optionnels. Sans eux, la proportion de résineux (NH) reste vide (NULL) et les étiquettes affichent `-`. La phase de conversion en forêt permanente (`PH_STRUCTURE`) est tout de même calculée, mais avec les seuils valables pour les **feuillus**. Dans les forêts riches en résineux, elle doit alors être interprétée avec prudence. TBk émet un avertissement à ce sujet dans le journal.

### Traitement par région

Si un champ d'attribut du périmètre est choisi sous **Region field in the perimeter layer**, *Generate BK* traite chaque région (chaque valeur unique du champ) individuellement, puis fusionne les résultats en une carte des peuplements globale. Si le champ reste vide, tout le périmètre est traité en une fois. Il s'agissait auparavant d'un outil distinct (*Generate BK Regionwise*).

**Cas d'usage** :

- **Aligner les limites de peuplements sur des régions**, p. ex. unités de desserte ou limites de propriété : les peuplements sont délimités indépendamment dans chaque région, aucune limite de peuplement ne traverse une limite de région.
- **Grandes surfaces** : le besoin en mémoire est réduit et les régions peuvent être calculées en parallèle.

**Condition préalable** : le périmètre doit déjà être subdivisé en ces régions, avec un champ d'attribut qui assigne sa région à chaque entité. Les entités ayant la même valeur sont regroupées. TBk ne découpe pas lui-même le périmètre selon des limites de région.

**Dans le résultat**, l'`ID` de chaque peuplement commence par le nom de la région, qui figure aussi dans l'attribut `div_id`.

Paramètres avancés pour les régions :

- **Number of regions processed in parallel** (par défaut : 1) — calcule plusieurs régions simultanément dans des processus d'arrière-plan. Si une région échoue, les autres continuent ; les régions échouées sont listées à la fin.
- **Treat small regions as a single stand** (par défaut : désactivé) — les régions inférieures au seuil de surface (par défaut : 1000 m²) sont reprises comme un seul peuplement, sans délimitation. C'est plus rapide ; hdom est alors une estimation.

!!! warning "Mémoire vive lors du traitement parallèle"
    Chaque processus a besoin de la mémoire vive de sa région, soit plusieurs Go pour les grandes régions. Commencer avec peu de processus (p. ex. 2) et surveiller l'utilisation de la mémoire.

## Phase 3 — Additional Modules (optionnel)

Selon besoin, sur la base de la carte des peuplements terminée de la phase 2 :

- **Densité locale** — délimiter des zones de densité de peuplement différente au sein des polygones (fait déjà partie de *Generate BK* par défaut ; à exécuter séparément pour utiliser d'autres seuils)
- **Stade de développement (ddom/SD)** et **estimation du volume (V)** — estimer des attributs dérivés
- **OS Change** — calculer le changement entre deux états de carte TBk
- **Export/import WIS.2** — interface avec WIS.2 Web/Desktop

Détails sur tous les outils : voir [Outils → f Additional Modules](tools.md#f-additional-modules).
