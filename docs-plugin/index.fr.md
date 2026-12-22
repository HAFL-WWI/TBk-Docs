# Plugin TBk — Documentation technique

Bienvenue dans la **documentation technique** du plugin TBk (QGIS) — installation, utilisation, outils, workflows et jeux de données utilisés.

!!! info "Prototype"
    Ceci est le prototype de la documentation technique, séparée de la [documentation de contenu](https://HAFL-WWI.github.io/TBk-Docs/tbk/) (contenu des cartes des peuplements, légendes, interprétation). Les deux documentations sont construites indépendamment sous forme de sites/PDF distincts.

    Le contenu ci-dessous se rapporte à la **version 0.5.0** du plugin ([release ↗](https://github.com/HAFL-WWI/TBk/releases/tag/v0.5.0), branche `main` du [dépôt du plugin TBk](https://github.com/HAFL-WWI/TBk)).

## Nouveautés de la version 0.5.0

- **Un seul workflow principal** : *Generate BK* remplace aussi *Generate BK Regionwise*. Les régions sont désormais une option, voir [Traitement par région](workflows.md#traitement-par-region).
- **Traitement parallèle** de plusieurs régions et **reprise** des exécutions interrompues, voir [Utilisation](anwendung.md#reprendre-une-execution-interrompue).
- Les **densités locales** sont calculées par défaut.
- **Degré de mélange optionnel** : *Generate BK* fonctionne aussi sans raster MG, voir [Workflows](workflows.md#sans-degre-de-melange-mg).
- **Styles intégrés** : la carte des peuplements s'affiche directement dans la représentation TBk, même sans le projet QGIS.
- **Nouveaux outils** : phase de conversion en forêt permanente et hdom pour des peuplements existants, voir [Outils](tools.md#e-postprocessing-attributes).
- **Version de TBk** indiquée dans la boîte à outils, dans le journal et dans les métadonnées de la carte des peuplements.

!!! warning "À noter lors du passage depuis une version antérieure"
    - Dans vos scripts et modèles, remplacer `TBk:Generate BK Regionwise` par `TBk:Generate BK` (champ de région : paramètre `fieldname_region`).
    - L'attribut contenant le nom de la région s'appelle désormais `div_id` (auparavant `ID_meta`).
    - Si les densités locales ne sont pas nécessaires, il faut désormais décocher soi-même **« Calculate local densities »**.

## État de développement après la 0.5.0

Déjà dans la branche `dev/main`, mais **pas encore dans la version publiée 0.5.0** :

- **Prétraitement** (*TBk prepare VHM (and MG)*) : `.vrt` en entrée, découpage plus rapide des grands VHM, remplacement des NoData, sous-dossier pour la sortie, contrôle du système de coordonnées. Voir [Workflows](workflows.md#nouveautes-apres-la-version-050).

## Structure de cette documentation

- **[Installation](installation.md)** — prérequis, installation du plugin dans QGIS
- **[Utilisation](anwendung.md)** — utilisation de base du plugin
- **[Workflows](workflows.md)** — déroulements typiques, étape par étape
- **[Outils](tools.md)** — aperçu des différents outils/algorithmes
- **[Données](datensaetze.md)** — données d'entrée requises/prises en charge

## Voir aussi

- [Documentation de contenu ↗](https://HAFL-WWI.github.io/TBk-Docs/tbk/) — ce que montrent les cartes TBk sur le plan du contenu
- [Dépôt du plugin TBk ↗](https://github.com/HAFL-WWI/TBk)
