---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/curve.html"
breadcrumb-title: ""
description: Utilisez le nœud Courbe pour ajuster les valeurs de texture à l’aide de courbes personnalisables afin de contrôler avec précision la couleur et la luminosité.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Curve
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Courbe
user-guide-description: ""
user-guide-title: ""
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '608'
ht-degree: 2%
---

# Courbe

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Noeud atomique : Courbe](../atomic-nodes.resources/comp_curve.png "Noeud atomique : Courbe"){width="200px"}

<b>Entrée :</b> Noeuds atomiques

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Remappe les valeurs d’une image à l’aide d’une courbe personnalisée.

Le nœud fournit une interface pour le remappage de tonalité d’image, similaire à d’autres applications d’édition d’image 2D. L’utilisateur peut placer des points et ajuster les courbes de Bézier pour remapper l’entrée, qui peut être en niveaux de gris ou en couleurs.Il est particulièrement utile avec les transitions de dégradé pour les remapper sur un profil d&#39;height spécifique, car il permet une modélisation très précise des profils de biseau et similaires.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="curve.resources/curve-tooltip.gif" alt="infobulle courbe" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Contrairement à la plupart des autres nœuds, le nœud Courbe n&#39;a pas d&#39;interface standard standard avec les curseurs et les paramètres, mais présente plutôt un éditeur de courbes complet. Voir la section ci-dessous, qui peut être développée, pour savoir comment l’utiliser.

[Cela signifie toutefois qu&#39;aucun des paramètres d&#39;un nœud Courbe ne peut être exposé à un sous-graphe](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md). La seule option ici est d&#39;utiliser un [commutateur multiple](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md) pour basculer entre différents profils de courbe.



## Paramètres

|  |  |
| --- | --- |
| <b>Appliquer/Exposer la courbe</b> *Booléen* | Permet de copier la courbe utilisateur vers la sortie au lieu de l’appliquer à l’image d&#39;entrée |
| <b>Adressage des courbes</b> *Booléen* | Ce paramètre détermine la façon dont les pixels HDR hors de la plage [0, 1] dans l’entrée sont traités : bridés ou pliés jusqu’à [0, 1]. |
| <b>Courbe</b> *Tableau de touches de courbes* | Courbe personnalisée utilisée pour mapper les valeurs de niveaux de gris en entrée.   Peut être modifié à l&#39;aide de l&#39;[éditeur de courbes](#curve-editor). |

## Éditeur de courbes

### Création et déplacement d’un point

Pour créer un point, double-cliquez simplement n’importe où sur la vue Courbe :

![](curve.resources/createmovepoint.gif)

### Contrôle de l’influence des points

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Afin d&#39;obtenir des résultats précis, les nœuds de courbe offrent différents modes pour chaque point:

</td>
<td style="border: 0;" valign="top">

![](curve.resources/curvepointsmodes.gif){zoomable="yes"}

</td>
</tr>
</table>

![](curve.resources/reset.png){width="20px"} Réinitialisez le mode de point à la valeur par défaut.

![](curve.resources/lock.png){width="20px"} Verrouillez/déverrouillez les 2 gestionnaires Bézier afin que l&#39;utilisateur puisse les déplacer ensemble ou indépendamment.

![](curve.resources/bezier_both.png){width="20px"} Les deux côtés du point sont contrôlés par un gestionnaire Bézier.

![](curve.resources/bezier_r.png){width="20px"} Le côté droit du point est contrôlé par un gestionnaire Bézier tandis que le côté gauche reste plat.

![](curve.resources/bezier_l.png){width="20px"} Le côté gauche du point est contrôlé par un gestionnaire Bézier tandis que le côté droit reste plat.

![](curve.resources/flat.png){width="20px"} Les côtés des points restent plats

### Afficher l’histogramme d’entrée

Vous pouvez afficher/masquer l&#39;histogramme de votre saisie en cliquant sur ![](curve.resources/histogram.png){width="20px"}.

![](curve.resources/input_histogram.png)

### Contrôle individuel de chaque couche (entrée de couleur)

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Lorsque vous saisissez un nœud de couleur, vous avez la possibilité d’ajuster la courbe de chaque couche :

Sélectionnez simplement la courbe que vous souhaitez ajuster dans la liste déroulante située en haut à droite :

</td>
<td style="border: 0;" valign="top">

![](curve.resources/channels_curves.png){zoomable="yes"}

</td>
</tr>
</table>

En mode Courbe RGB, vous pouvez basculer les courbes de canal individuelles en cliquant sur ![](curve.resources/channels.png){width="20px"}.



### Alignement, mise en miroir et inversion

Si vous cliquez avec le bouton droit de la souris sur la vue Courbe, vous obtiendrez d&#39;autres options.

* **Aligner en haut :** alignez les points sélectionnés horizontalement sur le plus haut.
* **Aligner au milieu :** alignez les points sélectionnés horizontalement sur l&#39;height moyen de la sélection.
* **Aligner en bas :** alignez les points sélectionnés horizontalement sur le point le plus bas.
* **Répartir horizontalement/verticalement :** répartir les points sur l&#39;axe sélectionné
* **Symétrie horizontale/verticale :** inversez les points sélectionnés en fonction de l&#39;axe sélectionné.
* **Symétrie horizontale/verticale :** reflète la totalité de la courbe, en fonction de l&#39;axe sélectionné

### Raccourcis clavier

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>LMB + Glisser</b>

Tracez une zone de sélection.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Maj + Glisser</b>

Contraindre le mouvement sur l’axe X ou Y.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/shift_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Alt + LMB + Glisser</b>

Rompez temporairement les poignées pour les déplacer indépendamment.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/alt_lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Réglage du cadrage de la courbe

Lors de l’ajustement des gestionnaires, vous pouvez vous trouver dans un cas où un gestionnaire passe par-dessus la vue de courbe.

Dans ce cas, vous pouvez utiliser le bouton ![](curve.resources/fit.png){width="20px"} pour adapter la taille au contenu.

Le bouton ![](curve.resources/frame.png){width="20px"} réinitialise le niveau de zoom à 1.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/adjust_frame.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>


## Connecteurs d’entrée

|  |  |
| --- | --- |
| <b>Entrée</b> *Niveaux de gris/Couleur* PRINCIPAL | Image à traiter. |


## Exemples

*Bientôt disponible.*
