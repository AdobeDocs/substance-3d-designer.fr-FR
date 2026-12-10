---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/interface/the-graph-view/graph-items/frame.html"
breadcrumb-title: ""
description: Utilisez les cadres dans la vue du graphe de données Substance 3D Designer pour organiser et regrouper les nœuds afin d’obtenir une meilleure clarté visuelle.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Frame
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Cadre
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1717'
ht-degree: 1%
---

# Cadre

<table>
<tr style="border: 0;">
<td width="25.00%" style="border: 0;" valign="top">

![Élément de Graphe : Cadre](../graph-items.resources/graphatomic_frame.png "Élément de Graphe : Cadre"){width="200px"}

</td>
<td width="75.00%" style="border: 0;" valign="top">

Un cadre facilite la lisibilité et la mise en page des graphes, en regroupant visuellement les objets dans ce graphe et en vous permettant de déplacer facilement tous ces objets ensemble.

Par exemple, les cadres peuvent être nommés et colorés de sorte que la structure du graphe ressorte clairement lors d&#39;une présentation, ce qui est très utile à mesure que la complexité du graphe augmente.

Ils peuvent également être annotés et fonctionnent ainsi comme un outil de documentation pour expliquer pourquoi certains nœuds ont été configurés d&#39;une manière spécifique.

</td>
</tr>
</table>

## Apparence

Selon la position du curseur de la souris ou s’il fait partie d’une sélection, un cadre se présente dans différents styles visuels pour vous indiquer si vous pouvez interagir avec lui et comment.

+++ Par défaut

Par défaut, le cadre est un rectangle dont les coins arrondis sont remplis de la couleur sélectionnée dans sa propriété **Couleur Cadre**. Une teinte plus foncée de cette couleur est appliquée sur le contour du cadre.

Le titre défini dans la propriété **Titre** est gris dans le coin supérieur gauche du cadre.

![Cadre (état par défaut)](frame.resources/graph-frames-default.png "Cadre (état par défaut)"){width="512px" align="center"}

+++

+++ Survol de l’en-tête

Lorsque vous survolez le haut du cadre, une barre d’en-tête s’affiche.

Le cadre peut être déplacé en faisant glisser cette barre d’en-tête ou son titre.

![Cadre (état de survol)](frame.resources/graph-frames-hover.png "Cadre (état de survol)"){width="512px" align="center"}

+++

+++ Sélection

Lorsque cette option est sélectionnée, le contour du cadre est surligné en bleu. Le contour s’épaissit.

![Cadre (état sélectionné)](frame.resources/graph-frames-selected.png "Cadre (état sélectionné)"){width="512px" align="center"}

+++

## Création de cadres

Les mots de cadre peuvent être ajoutés dans n’importe quel type de graphe, de l’une des manières suivantes :

+++ Menu Nœud

Appuyez sur la **barre d&#39;espace** dans la Vue du graphe pour ouvrir le **menu Nœud**, puis sélectionnez l&#39;élément « Cadre » dans la liste.

Tapez `frame` dans le champ de recherche pour faire apparaître l&#39;élément et le trouver plus rapidement.

+++

+++ Raccourci

Si un raccourci de clavier est associé à l&#39;élément « Cadre » dans les [Préférences](../../../../interface/preferences-window/preferences-window.md), appuyez sur ce raccourci lorsque la Vue du graphe est active.

+++

+++ Menu contextuel

En Vue du graphe de compte, appuyez sur <b>RMB</b> sur n&#39;importe quel objet ou dans un espace vide et sélectionnez l&#39;option <b>Ajouter un Cadre</b>.

+++

+++ barre d’outils graphe

Dans la barre d&#39;outils Vue du graphe, cliquez sur le bouton Cadre dans la <b>Palette de noeuds</b>.

+++

+++ Bibliothèque

Dans la bibliothèque, sélectionnez la catégorie **Éléments de Graphe**, puis faites glisser l&#39;élément « Cadre » dans la Vue du graphe de données.

+++

### Sélections de cadrage

Si une sélection est active dans un graphe lors de la création d’un cadre, ce cadre est automatiquement ajusté pour inclure entièrement les objets sélectionnés.

En gardant cela à l’esprit, la création de cadres à l’aide d’un raccourci de clavier rend encore plus rapide la cadre du contenu dans un graphe.

![Cadres : cadrage des sélections](frame.resources/graph-frames_creation.gif "Cadres : cadrage des sélections"){zoomable="yes" align="center"}

>[!TIP]
>
> Lors de la création d’un cadre, sa propriété Titre devient automatiquement active pour vous permettre de modifier immédiatement le titre du cadre.

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Coloration aléatoire

Lors de la création d’un cadre, sa couleur est définie par défaut sur une teinte aléatoire.

Ce comportement peut être activé à l&#39;aide d&#39;une option dédiée dans la section **Graphe** des [Préférences](../../../../interface/preferences-window/preferences-window.md#graph) : « Utilisez des couleurs aléatoires lors de la création de nouveaux cadres.

</td>
<td width="40%" style="border: 0;" valign="top">

![graphe-cadres-random-colors.gif](frame.resources/graph-frames-random-colors.gif){zoomable="yes"}

</td>
</tr>
</table>


## Manipulation des cadres

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Les cadres peuvent être <b>panoramiques</b> en faisant glisser leur barre de titre ou d&#39;en-tête et <b>redimensionnés</b> en faisant glisser l&#39;une de leurs bordures ou de leurs angles.

L’illustration met en évidence les zones d’interaction pour le panoramique (bleu) et le redimensionnement (jaune).

</td>
<td width="40%" style="border: 0;" valign="top">

![Cadres : zones d&#39;interaction](frame.resources/graph-frames_interaction-zones.png "Cadres : zones d&#39;interaction")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### contraint de grille

Par défaut, un cadre contraint à la grille moyenne lorsqu’il est déplacé ou redimensionné.

Maintenez la touche <b>Ctrl</b> (Windows) / <b>Cmd</b> (macOS) enfoncée pour déplacer ce contraint vers la petite grille pour des réglages plus fins.

</td>
<td width="40%" style="border: 0;" valign="top">

![Cadres : contraint des Grilles](frame.resources/graph-frames_grid-snapping.gif "Cadres : contraint des Grilles"){zoomable="yes"}

</td>
</tr>
</table>

## Propriétés

Lorsqu&#39;un cadre est sélectionné, les propriétés suivantes sont disponibles dans le dock [Propriétés](../../../../interface/properties/properties.md) :

+++ Titre

Le **Titre** se trouve en haut à gauche du cadre. Sa visibilité du titre peut être activée ou désactivée à l&#39;aide de la propriété **Titre visible**.

La taille du titre peut être verrouillée à une taille d’écran minimale afin qu’il reste lisible lors d’un zoom arrière sur le graphe. Pour ce faire, cochez l&#39;option Titres du Cadre dans la liste déroulante **Informations** de la barre d&#39;outils [Vue du graphe](../../../../interface/the-graph-view/the-graph-view.md).

![Cadres : Titre](frame.resources/graph_frames_title.gif "Cadres : Titre"){zoomable="yes"}

+++

+++ Description

La **Description** est une partie de texte supplémentaire facultative qui peut être utilisée pour annoter le contenu du cadre.

Le texte peut être mis en forme à l’aide d’étiquettes de HTML. Cette mise en forme est basculée en cliquant sur le bouton ![](frame.resources/graph-frames_html-markup-button.png) **Annotation de HTML**.

Pour en savoir plus, consultez la section Description ci-dessous.

![Cadres : Description](frame.resources/graph-frames_description.gif "Cadres : Description"){zoomable="yes"}

+++

+++ Couleur

La **couleur du Cadre** est utilisée pour remplir le cadre dans la Vue du graphe. Lors de la création du cadre, la couleur est [définie de manière aléatoire](#random-coloring) par défaut.

Utilisez le sélecteur de couleurs pour modifier la couleur. Le canal Alpha de la couleur contrôle l&#39;*opacité* du cadre, où une valeur de 0 signifie que le cadre est entièrement transparent.

![Cadres : Color](frame.resources/graph-frames_colour.gif "Cadres : Color"){zoomable="yes"}

+++

## Description

Un cadre peut être annoté avec un texte qui sera placé dans le cadre. Le texte est aligné à gauche et commence dans le coin supérieur gauche du cadre. Utilisez la propriété [Description](#properties) du cadre pour modifier ce texte.

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Standard

Le <b>Titre</b> s&#39;affiche dans une police en gras située en haut à gauche du cadre. La visibilité du titre peut être activée ou désactivée.

Sa taille peut être verrouillée à une taille d’écran minimale afin qu’il reste lisible lors d’un zoom arrière sur le graphe. Pour ce faire, cochez l&#39;option Titres du Cadre dans la liste déroulante <b>Informations</b> de la barre d&#39;outils [Vue du graphe](../../../../interface/the-graph-view/the-graph-view.md).

</td>
<td width="40%" style="border: 0;" valign="top">

![Cadre (description par défaut)](frame.resources/graph-frames-descr.png "Cadre (description par défaut)"){zoomable="yes"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### formatage de HTML

Le texte peut être mis en forme à l&#39;aide de balises de HTML dans la propriété **Description** du cadre. La mise en forme doit être activée à l&#39;aide du bouton ![](frame.resources/graph-frames_html-markup-button.png) **Annotation de HTML** dans cette même propriété.

</td>
<td width="40%" style="border: 0;" valign="top">

![Cadre (description au format HTML)](frame.resources/graph-frames-descr-html.png "Cadre (description au format HTML)"){zoomable="yes"}

</td>
</tr>
</table>

Vous pouvez copier et coller cet exemple dans la propriété Description du cadre pour tester cette fonctionnalité par vous-même :

```
<h2>HTML formatting</h2>

<p>This is a description formatted using <b>HTML markup</b>.</p>

<p>Formattig text makes it more <i>pleasant</i>, <font color="#CC8822">impactful</font> and <code>clearly structured</code> for users.</p>

<p><img src="image_filepath">  Images are also supported! <sup>How nice!</sup></p>
```

Voici une liste de balises utiles pour la mise en forme du texte :

+++ balises de formatage de HTML

|                          |                                             |
|--------------------------|---------------------------------------------|
| Gras | `<b>...</b>` |
| Italique | `<i>...</i>` |
| Couleur | `<font color="#4A567C">...</font>` |
| Paragraphe | `<p>...</p>` |
| Saut de ligne | `<br>` |
| Intitulés | `<h1>...</h1>`, `<h2>...</h2>`, etc. |
| Image | `<img src="{path_to_image}">` |
| Exposant | `<sub>...</sub>` |
| Liste non triée (puces) | `<ul>   <li>...</li>   <li>...</li>  </ul>` |
| Liste triée (numéros) | `<ol>   <li>...</li>   <li>...</li>  </ol>` |
| Code | `<code>...</code>` |


+++

## Règles d’inclusion

Un objet est considéré comme inclus dans un cadre s’il répond à sa règle d’inclusion. Ces règles varient en fonction de l’objet et du cas particulier. Ils sont répertoriés ci-dessous.

Le symbole jaune de chaque illustration représente le point ou la zone qui doit se trouver entièrement dans les limites d’un cadre pour qu’un objet soit inclus dans ce cadre.

+++ Nœuds

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Le **point central** est utilisé.

Les badges, connecteurs et informations affichés sous le nœud sont tous ignorés.

</td>
<td width="25%" style="border: 0;" valign="top">

![inclusion de Cadre : nodes](frame.resources/frame_inclusion_node.png "inclusion de Cadre : nodes")

</td>
</tr>
</table>

+++

+++ Nœuds connectés

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Le **point central** du nœud *hôte* est utilisé.

Le nœud hôte est le nœud auquel un nœud est ancré.

Si plusieurs nœuds sont ancrés dans une chaîne, le nœud hôte du dernier nœud ancré est utilisé pour toute la chaîne.

</td>
<td width="40%" style="border: 0;" valign="top">

![inclusion de Cadre : nœuds ancrés](frame.resources/frame_inclusion_node_docked.png "inclusion de Cadre : nœuds ancrés")

</td>
</tr>
</table>

+++

+++ Nœuds hauts

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Les nœuds peuvent être d&#39;heights différents, selon leur nombre de connecteurs d&#39;entrée ou de sortie.

Lorsque des connecteurs sont affichés ou masqués, ajoutés ou supprimés, l&#39;height du nœud s&#39;ajuste à partir de son *centre*.

</td>
<td width="25%" style="border: 0;" valign="top">

![inclusion de Cadre : grands nœuds](frame.resources/frame_inclusion_node_tall.png "inclusion de Cadre : grands nœuds")

</td>
</tr>
</table>

+++

+++ Nœuds point

Le **point central** du point est utilisé.\
Les connecteurs, les icônes de portail et les noms sont tous ignorés.

![Inclusion de Cadre : nœuds de point](frame.resources/frame_inclusion_dot.png "Inclusion de Cadre : nœuds de point")

+++

+++ Commentaires


<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Le **point central** du *cadre de sélection* du commentaire (contour jaune) est utilisé.

Les commentaires parents ne suivent pas les règles d’inclusion des commentaires.\
À la place, le <b>point central</b> du nœud *parent* est utilisé.

Les badges, connecteurs et informations affichés sous le nœud sont tous ignorés.

</td>
<td width="50%" style="border: 0;" valign="top">

![inclusion de Cadre : comments](frame.resources/frame_inclusion_comment.png "inclusion de Cadre : comments")

</td>
</tr>
</table>

![inclusion de Cadre : commentaires parents](frame.resources/frame_inclusion_comment_parented.png "inclusion de Cadre : commentaires parents"){width="256px"}

+++

+++ Épingles

Le **conseil** de l&#39;icône d&#39;épingle est utilisé.

![inclusion du Cadre : épingles de navigation](frame.resources/frame_inclusion_pin.png "inclusion du Cadre : épingles de navigation")

+++

+++ Cadre

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Le **cadre de sélection** du cadre imbriqué est utilisé.

Cela signifie qu’un cadre imbriqué doit se trouver entièrement dans les limites d’un autre cadre pour être inclus dans ce dernier.

Le titre est ignoré.

</td>
<td width="40%" style="border: 0;" valign="top">

![inclusion de Cadre : cadres imbriqués](frame.resources/frame_inclusion_frame.png "inclusion de Cadre : cadres imbriqués")

</td>
</tr>
</table>

+++

## Ajuster la taille au contenu

![Cadres : adapter la taille au contenu](frame.resources/graph-frames_fit-size-to-content.png "Cadres : adapter la taille au contenu")

Lorsque vous effectuez des réglages dans votre graphe, il se peut qu’un cadre ne soit plus correctement ajusté à son contenu. Dans ce cas, il est possible d&#39;ajuster automatiquement la position et la taille du cadre afin qu&#39;il s&#39;ajuste à l&#39;étendue de son contenu, avec un remplissage d&#39;une cellule de grille moyenne.

Pour ce faire, cliquez sur **RMB** dans la barre de titre ou d&#39;en-tête du cadre (voir [Apparence](#appearance)) et sélectionnez l&#39;option <b>Adapter à la taille du contenu</b> dans le menu contextuel.

>[!NOTE]
>
> L&#39;option est disponible si au moins *un* objet de graphe respecte les [règles d&#39;inclusion](../../../../interface/the-graph-view/graph-items/frame/frame.md) du cadre.

<table style="border: 0">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Ajustement du texte de description

Si le cadre comporte une description, son contenu est ajusté pour utiliser tout espace vide en regard de la description, si possible.

Si aucun objet inclus ne peut être placé dans cet espace, l&#39;height du cadre est ajusté davantage pour s&#39;adapter à la description.

</td>
<td style="border: 0;" valign="top">

![Cadres : adapter la taille au contenu (avec description)](frame.resources/graph-frames_fit-description.png "Cadres : adapter la taille au contenu (avec description)")

</td>
</tr>
</table>

+++ Exemple

![Cadres : adapter la taille au contenu (GIF)](frame.resources/graph-frames_fit-size-to-content.gif "Cadres : adapter la taille au contenu (GIF)"){width="80%" align="left" zoomable="yes"}

+++

## Développement automatique

![Cadres : développement automatique](frame.resources/graph-frames_auto-expand.png "Cadres : développement automatique")

Au fur et à mesure que le graphe se développe, le contenu cadre devra peut-être être réorganisé. Les nœuds peuvent se déplacer pour faire de la place pour les ajouts ou le contenu peut devoir être plus espacé pour promouvoir la lisibilité.

Pour faciliter ces réglages, il est possible de développer automatiquement un cadre lors du déplacement de [objets inclus](#inclusion-rules) : maintenez la touche <b>Maj</b> enfoncée tout en déplaçant un objet pour que les bordures du cadre s&#39;ajustent automatiquement afin de maintenir cet objet dans leurs limites.

Cela s’applique également aux sélections qui peuvent inclure plusieurs objets. Dans ce cas, le cadre hôte de chaque objet est ajusté simultanément.

Si un objet n&#39;est pas entièrement entouré par les limites du cadre, mais qu&#39;il satisfait toujours à sa [règle d&#39;inclusion](#inclusion-rules), le cadre est ajusté pour l&#39;entourer entièrement d&#39;un remplissage supplémentaire d&#39;une cellule de grille moyenne dès que la touche <b>Maj</b> est enfoncée.

>[!NOTE]
>
> Bien que la touche <b>Maj</b> puisse être enfoncée ou relâchée à tout moment pendant le déplacement pour déclencher ou annuler le réglage automatique du cadre, elle *doit* être maintenue pendant la réalisation du déplacement pour effectuer efficacement le réglage.

+++ Exemple

![Cadres : développement automatique (par GIF)](frame.resources/graph-frames_auto-expand.gif "Cadres : développement automatique (par GIF)"){width="80%" align="left" zoomable="yes"}

+++

## Interaction indépendante avec les cadres et le contenu

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Maintenez `Alt` (Windows, Linux) / `⌥` (macOS) enfoncé avant de déplacer un cadre pour le déplacer indépendamment de son contenu.
Le contenu du cadre reste en place pendant le déplacement du cadre.

</td>
<td width="40%" style="border: 0;" valign="top">

![Cadres : déplacer le cadre uniquement](frame.resources/graph-frames-move-frame-only.gif "Cadres : déplacer le cadre uniquement"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Maintenez la touche `Alt` (Windows, Linux) / `⌥` (macOS) enfoncée avant de tracer un rectangle de sélection pour ignorer le cadre dans la sélection.\
Seul le contenu du cadre sera ajouté à la sélection.

</td>
<td width="40%" style="border: 0;" valign="top">

![Cadres : sélection du contenu uniquement](frame.resources/graph-frames-marquee-select-content-only.gif "Cadres : sélection du contenu uniquement"){zoomable="yes"}

</td>
</tr>
</table>
