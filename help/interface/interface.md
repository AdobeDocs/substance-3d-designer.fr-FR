---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/interface.html"
breadcrumb-title: ""
description: Découvrez l’interface de l’espace de travail Substance 3D Designer, notamment les affichages, les panneaux et les options de personnalisation.
helpx_creative_field: ""
helpx_description: Designer > Workspace
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Espace de travail
user-guide-description: ""
user-guide-title: ""
source-git-commit: 68f4e265ed6bfff47965698b9cee1dfe444bc5b6
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 1%
---

# Espace de travail

L&#39;espace de travail est divisé en zones distinctes appelées <b>docks</b>, qui peuvent être [redimensionnées, déplacées et non ancrées](../interface/customizing-your-wor/customizing-your-workspace.md) de la fenêtre principale de Designer dans un dock flottant.

Voici la disposition de dock par défaut de Designer :

![Fenêtre principale de Substance 3D Designer](interface.resources/interface-main-window.jpg "Fenêtre principale de Substance 3D Designer")

>[!NOTE]
>
> Mise à l’échelle de l’interface
> 
> Designer acquiert l&#39;échelle spécifique des éléments d&#39;interface utilisateur *à partir du système d&#39;exploitation*. Par conséquent, tout réglage de la mise à l’échelle de l’interface utilisateur doit être effectué dans les paramètres d’affichage du système d’exploitation.
> 
> Pour les systèmes Windows : pour vous assurer que les paramètres d&#39;affichage sont appliqués correctement dans Designer, *déconnectez-vous* de votre session utilisateur OS et reconnectez-vous après avoir modifié ces paramètres.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

## Menu principal et barre d’outils

La barre d&#39;outils principale vous permet d&#39;accéder à des menus supplémentaires, comme la [fenêtre Préférences](../interface/preferences-window/preferences-window.md), et comporte quelques boutons pour créer rapidement un nouveau graphe et pack de Substances.

</td>
<td style="border: 0;" valign="top">

![Menu principal et barre d&#39;outils](interface.resources/interface-main-toolbar.png "Menu principal et barre d&#39;outils")

</td>
</tr>
</table>

* <b>Fichier :</b>Vous permet de créer de nouveaux packs et de nouvelles ressources, ainsi que d&#39;enregistrer et de fermer les packs sur lesquels vous travaillez actuellement. Les fonctions de ce menu sont également disponibles sous forme de boutons rapides dans cette barre d’outils.
* <b>Modification :</b>Fournit des fonctions Annuler et Rétablir (disponibles sous forme de boutons rapides ci-dessous), ainsi qu&#39;un accès à [Préférences](../interface/preferences-window/preferences-window.md), pour une personnalisation dans la profondeur.
* <b>Outils :</b> contrôle la Substance Engine et vous permet d&#39;accéder au gestionnaire de plug-ins.
* <b>Windows :</b> vous permet de masquer ou d&#39;afficher n&#39;importe quelle fenêtre (certaines sont masquées par défaut) et de rétablir la disposition par défaut de la fenêtre.
* <b>Aide :</b>permet d&#39;accéder à des informations supplémentaires et à des ressources en ligne, telles que Substance Academy ou ce site Web de documentation.

## Menu principal et barre d’outils

![Menu principal et barre d&#39;outils](interface.resources/interface-main-toolbar.png "Menu principal et barre d&#39;outils")

La barre d&#39;outils principale est le point d&#39;accès à plusieurs fonctionnalités, paramètres et informations tels que les [Préférences](../interface/preferences-window/preferences-window.md).

Il propose également quelques boutons pour les fonctions de base :
* Création d’un graphe de Substance
* Chargement d’un pack
* Enregistrer tous les packages
* Annulation et rétablissement d’actions à l’aide des piles de l’historique déroulant

>[!NOTE]
>
>Sur **macOS**, le menu principal est déplacé vers la barre de menus macOS.

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## Explorateur

![Explorateur](interface.resources/interface-explorer.png "Explorateur"){zoomable="yes"}

La fenêtre de l&#39;Explorateur est le principal moyen de gérer [les packs](../before-you-start/overview/what-is-a-3d-file/what-is-a-substance-3d-file.md) et leurs [ressources](../resources/resources.md). C&#39;est ici que débutent et se terminent toutes les sessions de travail.

[En savoir plus →](the-explorer-window/the-explorer-window.md)

</td>
<td width="50%" style="border: 0;" valign="top">

## Bibliothèque

![Bibliothèque](interface.resources/interface-library.png "Bibliothèque"){zoomable="yes"}

Le dock Bibliothèque donne accès par défaut à tout le contenu inclus dans la bibliothèque Designer, ainsi qu&#39;à votre [contenu personnalisé](../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

[En savoir plus →](the-library/the-library.md)

</td>
</tr>
</table>


## Vue du graphe

Le dock de Vue du graphe est la fenêtre la plus importante de Substance 3D Designer. Il affiche les réseaux nodaux de tout type de graphe disponible dans Designer ([graphes de Substance](../compositing-graphs/substance-compositing-graphs.md), [graphes de fonction de Substance](../function-graphs/function-graphs.md), [graphes FX-Map](../function-graphs/fxmaps/fxmaps.md)) et vous permet de les créer et de les modifier.

[En savoir plus →](the-graph-view/the-graph-view.md)

![Vue du graphe](interface.resources/interface-graph-view.png "Vue du graphe")

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## Vue 2D

La vue 2D est un viewport d’affichage de la sortie des nœuds et des ressources bitmap. Il propose plusieurs modes de vue et outils de contrôle.

[En savoir plus →](2d-view/2d-view.md)

![vue 2D](interface.resources/interface-2d-view.png "vue 2D"){zoomable="yes"}

</td>
<td width="50%" style="border: 0;" valign="top">

## Vue 3D

La vue 3D héberge une visualisation d’une Scène 3D pour prévisualiser les matériaux, avec des environnements interchangeables pour différentes conditions d’éclairage. Il présente nos systèmes de rendu 3D internes.

[En savoir plus →](3d-view/3d-view.md)

![vue 3D](interface.resources/interface-3d-view.png "vue 3D"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

## Propriétés

Le dock Propriétés est une liste contextuelle d’attributs, de paramètres réglables et de données brutes qui permet de contrôler et de modifier les propriétés du contenu dans les vues Explorateur, Vue du graphe et 3D.

[En savoir plus →](properties/properties.md)

</td>
<td width="30%" style="border: 0;" valign="top">

![Propriétés](interface.resources/interface-properties.png "Propriétés"){zoomable="yes"}

</td>
</tr>
</table>
