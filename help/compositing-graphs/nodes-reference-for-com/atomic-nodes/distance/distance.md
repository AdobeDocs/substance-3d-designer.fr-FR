---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/distance.html"
breadcrumb-title: ""
description: Utilisez le nœud Distance pour calculer les maps distance des formes afin de créer des masques et des effets procéduraux.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Distance
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Distance
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 8%
---

# Distance

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Noeud atomique : Distance](../atomic-nodes.resources/comp_distance.png "Noeud atomique : Distance"){width="200px"}

<b>Entrée :</b> Noeuds atomiques

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Recherche la position du pixel blanc le plus proche dans un masque et génère soit un dégradé à partir de cette position, soit la couleur à cette position dans une image source.

Ce nœud crée une atténuation linéaire vers l’extérieur (dégradé) à partir de tous les pixels de la valeur d’entrée max. supérieure à 0,5 échelle de gris.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="distance.resources/distance-tooltip.gif" alt="infobulle de distance" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

L&#39;atténuation extérieure en expansion se terminera dès qu&#39;elle rencontrera une autre cellule : elles ne se chevaucheront jamais. En interne, il s&#39;agit en fait de calculer et d&#39;afficher la distance au pixel le plus proche > 0,5, le nœud de distance étant défini comme une pince/maximum.

Un mappage source facultatif permet de combiner les cellules avec la texture d’une map d&#39;entrée secondaire.

Le nœud de distance n&#39;est pas facile à maîtriser, mais ses principaux cas d&#39;utilisation consistent à étendre les masques existants de manière fiable (par rapport au flou et au réglage du contraste), à générer des cellules de bruit de type Voronoi et à biseauter les formes existantes avec un profil net et linéaire (qui peut être remappé ultérieurement).

Voir les [exemples](#examples) ci-dessous pour plus d&#39;informations.



## Paramètres

|  |  |
| --- | --- |
| <b>Mode colorimétrique</b> *Booléen* | Permet de basculer entre une image en niveaux de gris et une image en couleur. Modifie également le type d’entrée « Entrée source ». |
| <b>Distance maximale</b> *Flottant* | Ajuste la distance maximale de détection de la bordure la plus proche dans le masque, en pixels. |
| <b>Combiner la source/la distance</b> *Booléen* | Déterminez la manière dont l&#39;entrée « Source » facultative est combinée avec les cellules finales.<ul data-preserve-html="true"> <li data-preserve-html="true"><i>Combiner :</i> combine la valeur « Entrée source » avec le masque linéaire en fondu. Si l&#39;entrée &#39;Source input&#39; est connectée, sa valeur est combinée à la distance calculée.</li> <li data-preserve-html="true"><i>Source uniquement :</i> le résultat est une couleur unie provenant uniquement de l&#39;« entrée Source ».</li> </ul> |
| <b>Mode Distance</b> *Entier* | Sélectionne la méthode de calcul de la distance jusqu’à la bordure la plus proche dans le masque extrait :<ul data-preserve-html="true"> <li data-preserve-html="true"><i>Euclidéen :</i> somme des différences X/Y carrées.</li> <li data-preserve-html="true"><i>Manhattan :</i> somme des valeurs absolues des différences X/Y.</li> <li data-preserve-html="true"><i>Tchebychev :</i> valeurs absolues maximales des différences X/Y.</li> </ul>  <div><img alt="Exemples de mode Distance" class="" data-preserve-html="true" id="root_content_flex_items_position_position-par_table_copy_copy_copy_row-yj03rtt-column-0i13nfd_image" src="distance.resources/distance-comparison.jpg" title="Exemples de mode Distance"/></div> |

## Connecteurs d’entrée

|  |  |
| --- | --- |
| <b>Entrée de masque</b> *Niveaux de gris* PRINCIPAUX | Masque en niveaux de gris dont les bordures doivent être calculées pour une valeur de distance.   Un masque binaire est extrait de l&#39;image, en utilisant une valeur de seuil de 0,5, où toutes les valeurs au-dessus de ce seuil sont blanches et toutes les valeurs au-dessous sont noires. |
| <b>Entrée source</b> *Couleur/Niveaux De Gris* | Image en niveaux de gris facultative à partir de laquelle la valeur de pixel à la bordure la plus proche de l’entrée de masque doit être copiée. |


## Exemples

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex01.gif)

</td>
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex02.gif)

</td>
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex03.gif)

</td>
</tr>
</table>
