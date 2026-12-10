---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/interface/the-library.html"
breadcrumb-title: ""
description: Utilisez la bibliothèque de Substance 3D Designer pour accéder aux paramètres prédéfinis de nœuds, aux matériaux et au contenu personnalisé, et les gérer.
helpx_creative_field: ""
helpx_description: Designer > Interface > Library
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Bibliothèque
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# La bibliothèque

Cette page présente le panneau **Bibliothèque** de Substance 3D Designer, sa mise en page ainsi que les outils de recherche et de filtrage qu&#39;il propose.

![Bibliothèque](the-library.resources/library-main.png "Bibliothèque"){width="80%" zoomable="yes" align="center"}

## Vue d’ensemble

Le panneau **Bibliothèque** est un *gestionnaire de ressources* à double affichage, dans lequel vous pouvez rechercher et rassembler tous vos *actifs* avec lesquels vous devez travailler dans votre graphe.

Il surveille *les dossiers* sur votre disque dur ou sur un réseau qui sont ajoutés à la liste des [chemins de contrôle de bibliothèque](https://docs.substance3d.com/display/SDDOC/Project+Settings#ProjectSettings-proj-libraryLibrary) dans les [paramètres du projet](../../interface/preferences-window/project-settings/project-settings.md). Toute modification apportée à ces dossiers (ajout, suppression et mise à jour du contenu) est *reportée* sur la **bibliothèque**.

>[!WARNING]
>
> **À propos du contenu personnalisé**
> 
> Vos ressources personnalisées seront ajoutées à la **bibliothèque**, mais elles risquent de ne pas être visibles en raison des règles de filtrage définies pour les catégories existantes. Nous vous recommandons de créer vos propres filtres organisés en dossiers, pour vous assurer que votre contenu peut être trouvé de manière fiable lorsque vous travaillez sur vos projets.\
> Voir la section [Gestion du contenu et des filtres personnalisés](./managing-custom-content/managing-custom-content-and-filters.md) de la documentation pour plus d&#39;informations.

La **bibliothèque** peut surveiller toutes les ressources prises en charge par [Ressources](../../resources/resources.md) :

* Graphes de [packs de Substances](../../before-you-start/overview/overview.md) (SBS) et [archives de Substances](../../before-you-start/overview/overview.md) (SBSAR)
* [Images bitmap](../../resources/bitmap-resource/bitmap-resource.md)
* [Images vectorielles](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)
* [Graphes de fonction](../../function-graphs/function-graphs.md)
* [Fichiers AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)
* [Polices](../../resources/font-resource/font-resource.md)
* [scènes 3D](../../resources/3d-scene-resource/3d-scene-resource.md)

Le panneau est divisé en 2 parties principales :

* Section **Catégories** sur la gauche
* Section **Contenu** sur la droite

## Catégories

Située à gauche du panneau **Bibliothèque**, la section **Catégories** contient toutes les ressources *catégories* (c’est-à-dire les dossiers) et *filtres*, sous forme d’arborescence.\
Vous pouvez cliquer sur n&#39;importe quel élément de cette arborescence pour afficher son contenu, ainsi que le contenu de *tous ses éléments enfants*.

### Les catégories

Les catégories et les filtres par défaut contiennent tous les fichiers livrés avec Designer. Ils ne peuvent pas être modifiés ou supprimés.\
Les catégories par défaut sont les suivantes :

* Favoris : rassemble tous les actifs que vous avez marqués comme « Favoris »
* [Éléments de Graphe](../../interface/the-graph-view/graph-items/graph-items.md) : répertorie les objets spéciaux pour organiser les graphes
* [Noeuds atomiques](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) : répertorie les noeuds atomiques pour les [graphes de Substance](../../compositing-graphs/substance-compositing-graphs.md)
* [Nœuds FX-Map](../../function-graphs/fxmaps/fxmaps.md) : inclut les nœuds spécifiques aux graphes calculés par les nœuds [FX-Map](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)
* [Noeuds de fonction](../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/atomic-function-nodes.md) : répertorie les noeuds atomiques pour [les graphes de fonction](../../function-graphs/function-graphs.md)
* [générateurs de Textures](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/texture-generators.md) : contient des nœuds représentant [des graphes de Substances](../../compositing-graphs/substance-compositing-graphs.md) qui génèrent du contenu de manière autonome
* [Filtres](../../compositing-graphs/nodes-reference-for-com/node-library/filters/filters.md) : contient des nœuds représentant [des graphes de Substance](../../compositing-graphs/substance-compositing-graphs.md) qui modifient une entrée
* [Outils Spline et tracés](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-paths-tools.md) : catalogue des nœuds [Spline](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-tools.md) et [Tracés](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/path-tools.md)
* [Fonctions SDF](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md#sdf-functions) : inclut des nœuds pour la création de Fonctions SDF 3D, à utiliser avec les nœuds [Shape splatter v2](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) et [Visualiseur 3D](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md)
* [Fonctions](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md) : inclut les nœuds représentant [les graphes de fonction](../../function-graphs/the-function-graph/the-function-graph.md)
* [Vue 3D](../3d-view/3d-view.md) : offre du contenu lié aux cartes utilisées pour l&#39;éclairage basé sur l&#39;image dans une Scène 3D, comme dans la [vue 3D](../../interface/3d-view/3d-view.md), tel que des maps d&#39;environnement et des nœuds pour la création de maps d&#39;environnement
* MATÉRIAUX PBR : matériaux prédéfinis qui peuvent être utilisés comme marques de réservation pour tester d’autres nœuds, des « recettes » ou une configuration d’espace de travail personnalisée. Pour en savoir plus sur la création de matériaux, nous vous recommandons de consulter nos [exemples de matériau](../../compositing-graphs/creating-compositing-gra/material-samples/material-samples.md) dédiés.
* [Valeurs](../../compositing-graphs/nodes-reference-for-com/node-library/values/constant.md) : nœuds pour la génération de valeurs simples dans les graphes de Substance.

## Contenu

Le contenu de la **bibliothèque** s&#39;affiche sous la forme de *vignettes étiquetées*. Ces vignettes auront un aspect différent en fonction des facteurs suivants :

* Les [graphes de Substance](../../compositing-graphs/substance-compositing-graphs.md) dans les fichiers [SBS](../../before-you-start/overview/overview.md) et [SBSAR](../../before-you-start/overview/overview.md) sont représentés par leur *première sortie* ou par leur *icône personnalisée* si celle-ci a été définie par l&#39;auteur du graphe
* Les [bitmaps](../../resources/bitmap-resource/bitmap-resource.md) et les [images vectorielles (SVG)](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) sont représentées par un *rendu miniature* du bitmap lui-même
* Les fichiers [scènes 3D](../../resources/3d-scene-resource/3d-scene-resource.md), [graphes de fonction](../../function-graphs/the-function-graph/the-function-graph.md), [polices](../../resources/font-resource/font-resource.md) et [AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md) sont représentés par des *icônes génériques* pour chaque type

>[!WARNING]
>
> **En cas de problèmes de vignettes**
> 
> Notre étape de dépannage recommandée pour tout problème lié aux vignettes de la bibliothèque (image incorrecte, rendu bloqué sur l’icône d’actualisation, etc.) doit déclencher manuellement une *actualisation des vignettes*.\
> Pour ce faire, utilisez le bouton **Reconstruire les vignettes** dans la section [Bibliothèque](../../interface/preferences-window/preferences-window.md) de la [fenêtre Préférences](../../interface/preferences-window/preferences-window.md).

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### Utilisation d’une ressource de la bibliothèque

Pour utiliser une ressource de la bibliothèque, *faites-la glisser* vers l&#39;emplacement souhaité.\
Vous pouvez sélectionner *plusieurs* éléments dans la section **Contenu** en maintenant la touche **Ctrl** enfoncée tout en cliquant sur les éléments. Dans ce cas, l&#39;opération glisser-déposer placera les nœuds dans le graphe pour *l&#39;ensemble de la sélection*.

</td>
<td width="50%" style="border: 0;" valign="top">

![Suppression d&#39;un nœud de la bibliothèque](the-library.resources/library-create-node.gif "Suppression d&#39;un nœud de la bibliothèque"){zoomable="yes"}

</td>
</tr>
</table>

### Recherche d’une ressource par nom

La barre de **recherche**, située en haut à gauche de la section **Contenu**, vous permet de rechercher *n’importe quelle ressource par nom*. Lors de la recherche de contenu de cette manière, la sélection actuelle dans la section **Catégories** est ignorée et la *totalité du contenu* dans la **bibliothèque** est recherchée.\
Vous pouvez filtrer les résultats de la recherche par *type de graphe*, à l&#39;aide de l&#39;icône ![](the-library.resources/library-icon-search-filter.png) **Filtrer par...** située en regard de la barre **Rechercher**.

>[!NOTE]
>
> La barre de recherche tient compte du nom de l&#39;actif que vous recherchez, mais également des *balises* que l&#39;actif peut contenir ou de la *catégorie* à laquelle il appartient.\
> Par exemple, la saisie de « *Normal* » répertorie tous les actifs pouvant être utilisés pour générer ou modifier une map normal. C&#39;est un bon moyen de découvrir de nouveaux nœuds, et donc de nouvelles possibilités !

![Recherche de ressources dans la bibliothèque](the-library.resources/library-search-2.png "Recherche de ressources dans la bibliothèque"){width="80%" zoomable="yes" align="center"}

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

### Visualisation des ressources de la bibliothèque

En utilisant le bouton déroulant ![](the-library.resources/library-icon-view-mode.png) **Mode d&#39;affichage**, vous pouvez sélectionner la taille d&#39;affichage des éléments de contenu.

</td>
<td width="25%" style="border: 0;" valign="top">

![Mode d’affichage des ressources de bibliothèque](the-library.resources/library-display-modes.png "Mode d’affichage des ressources de bibliothèque")

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Le bouton ![](the-library.resources/library-icon-toggle-label.png) **Activer/Désactiver les étiquettes** vous permet d&#39;afficher ou de masquer les étiquettes des nœuds.

</td>
<td width="50%" style="border: 0;" valign="top">

![Bouton à bascule des libellés](the-library.resources/library-toggle-label.png "Bouton à bascule des libellés"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Lorsque vous placez le curseur sur un élément de contenu, une info-bulle s&#39;affiche après un court instant pour afficher une *description* de l&#39;élément si son auteur en a fourni une.\
*Cliquez avec le bouton droit* sur l&#39;élément pour afficher des informations supplémentaires, notamment le chemin d&#39;accès au fichier source de cet élément.

</td>
<td width="40%" style="border: 0;" valign="top">

![Info-bulle des informations sur les ressources](the-library.resources/library-item-tooltip.png "Info-bulle des informations sur les ressources"){zoomable="yes"}

</td>
</tr>
</table>

>[!NOTE]
>
> Pour les [instanciers](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md), c&#39;est-à-dire les non-noeuds atomiques, ce chemin est un *hyperlien* qui affichera le fichier dans l&#39;explorateur de fichiers du système.\
> Les noeuds atomiques utilisent un chemin d’accès spécial (par exemple, `graphatomic://`, `structure://`, ...) sur lequel vous ne pouvez pas cliquer, car il pointe vers une bibliothèque interne.

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Favoris

Vous pouvez ajouter n&#39;importe quel élément de la section <b>Contenu</b> à votre liste **Favoris** à l&#39;aide du bouton ![](the-library.resources/library-icon-favoritepng.png) **Ajouter aux favoris**. Le bouton vous permet également de *supprimer* du contenu de cette liste s&#39;il a déjà été ajouté.

Lorsque du contenu est ajouté à cette liste, il est disponible dans la catégorie **Favoris** de la **Bibliothèque** et s&#39;affiche dans le *haut* de la liste de menus **Nœud** lors de la recherche d&#39;un nœud dans le graphe, à condition que les termes de recherche y correspondent.

</td>
<td width="30%" style="border: 0;" valign="top">

![Favoris dans la bibliothèque](the-library.resources/library-favourites.png "Favoris dans la bibliothèque"){zoomable="yes"}

</td>
</tr>
</table>
