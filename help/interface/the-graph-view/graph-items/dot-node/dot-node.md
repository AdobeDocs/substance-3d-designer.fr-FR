---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/interface/the-graph-view/graph-items/dot-node.html"
breadcrumb-title: ""
description: Utilisez les nœuds de point et les nœuds de portail dans Substance 3D Designer pour créer des points de connexion et organiser le flux de graphe.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Nœud Point (également Portal)
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '567'
ht-degree: 0%
---

# Nœud Point (également Portal)

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Élément de Graphe : Nœud point (également portail)](../graph-items.resources/graphatomic_dot.png "Élément de Graphe : Nœud point (également portail)"){width="200"}

</td>
<td width="75%" style="border: 0;" valign="top">

Le nœud **Point** est un assistant qui vous permet de simplifier et de nettoyer les graphes en réacheminant et en regroupant les connexions. Elle est particulièrement utile pour les graphes avec de nombreuses connexions longues s&#39;exécutant sur d&#39;autres connexions ou nœuds.

Une paire de nœuds Dot peut être utilisée comme **portails** pour masquer une connexion sur une longue distance ou dans des endroits où le routage de la connexion serait difficile.

</td>
</tr>
</table>

## Création de nœuds Point

Les nœuds de point peuvent être ajoutés dans n’importe quel type de graphe, de l’une des manières suivantes :

+++ Insérer sur le lien

Maintenez la touche **Alt** enfoncée tout en survolant une connexion pour afficher l&#39;aperçu du nœud Point, puis cliquez sur LMB pour ajouter un nœud Point sur la connexion à cet emplacement.

![Insertion d&#39;un nœud de point](dot-node.resources/dot-node-insert-optim.gif "Insertion d&#39;un nœud de point"){zoomable="yes" align="center"}

+++

+++ Connecteur de nœud

Appuyez sur la touche **Alt** tout en faisant glisser une nouvelle connexion à partir d&#39;un connecteur de nœuds pour insérer un nœud Point à cet emplacement.

Vous pouvez continuer à faire glisser la nouvelle connexion et répéter l&#39;opération pour router cette connexion comme vous le souhaitez.

![Point : création à partir du connecteur](dot-node.resources/graph-dot_create-from-connector.gif "Point : création à partir du connecteur"){width="80%" zoomable="yes" align="center"}

+++

+++ Menu Nœud

Appuyez sur la **barre d&#39;espace** pour afficher le **menu Nœud**, puis sélectionnez l&#39;élément Point ou saisissez `dot` dans le champ de recherche pour faire apparaître l&#39;élément et le trouver plus rapidement.

![Nœud point dans le menu Nœud](dot-node.resources/dot-node-insert-menu.png "Nœud point dans le menu Nœud"){width="80%" zoomable="yes" align="center"}

+++

>[!TIP]
>
> Lorsqu&#39;un nœud Point est créé, sa propriété « Name » est automatiquement mise en avant afin que vous puissiez immédiatement modifier le nom du nœud.

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## Fusion des liens

Maintenez la touche **Alt** enfoncée tout en déplaçant un nœud Point sur des liens provenant de la même source que celle du nœud Point pour les fusionner.

</td>
<td width="40%" style="border: 0;" valign="top">

![Fusion des liens](dot-node.resources/dot-node-congrenate-links-optim.gif "Fusion des liens"){zoomable="yes"}

</td>
</tr>
</table>

## Portails

<table style="border: 0">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

![Nœud point comme portail - icône](dot-node.resources/dot-node-portal.png "Nœud point comme portail - icône")

</td>
<td width="85%" style="border: 0;" valign="top">

Les nœuds point peuvent être utilisés comme **portails** pour envoyer des données sur une longue distance dans le graphe sans avoir un lien long encombrant qui nuit à la lisibilité. Cela masque efficacement le lien entre les nœuds Point.

</td>
</tr>
</table>

![Nœud point comme portail](dot-node.resources/dot-node-portal-demo.gif "Nœud point comme portail"){width="80%" zoomable="yes" align="center"}

### Création de portails

Un portail est automatiquement créé entre deux nœuds Dot - un émetteur et un récepteur - lorsque le nœud Dot de l&#39;émetteur est nommé. Pour nommer un nœud Point, définissez un identifiant unique dans sa propriété **Name**.

Lorsqu&#39;un ou plusieurs nœuds Dot nommés existent dans un graphe, n&#39;importe quel nœud Dot peut y être connecté en tant que récepteur en :

* la création d&#39;une liaison entre l&#39;entrée du récepteur et la sortie d&#39;un émetteur;
* Sélection du nom de l&#39;émetteur dans la propriété **Portail d&#39;entrée** du récepteur.

La duplication ou la copie de récepteurs préserve leur connexion à l&#39;émetteur en tant que portail.

### Identification des portails

Les points nodaux utilisés comme portails ont une icône de signal sans fil placée à côté du connecteur utilisé comme portail.

La sélection d&#39;un nœud Point utilisé comme portail affiche ses connexions masquées à d&#39;autres portails sous la forme d&#39;une ligne en pointillés.

### Suppression de portails

Un portail est supprimé lorsque le **nom** de l&#39;émetteur est effacé ou lorsque la connexion masquée est supprimée par :

* Sélectionner un portail, puis sélectionner la connexion masquée et la supprimer ;
* Sélectionnez le récepteur et appuyez sur le bouton **X** en regard du menu déroulant **Portail d&#39;entrée** dans Propriétés.

>[!IMPORTANT]
>
> L&#39;utilisation de nœuds Point comme portails n&#39;est pas prise en charge dans [FX-Map graphe](../../../../function-graphs/fxmaps/fxmaps.md).

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### Tutoriel

Nous avons créé un tutoriel dédié aux nœuds Dot en tant que portails. Cliquez sur la vignette pour l’afficher sur YouTube.

</td>
<td width="50%" style="border: 0;" valign="top">

[![dot-node-portal-tutorial.jpg](dot-node.resources/dot-node-portal-tutorial.jpg)](https://www.youtube.com/watch?v=n8ihB3YBRPo)

</td>
</tr>
</table>
