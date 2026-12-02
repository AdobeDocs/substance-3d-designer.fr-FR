---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/bitmap.html"
breadcrumb-title: ""
description: Utilisez le nœud Bitmap pour importer et utiliser des images bitmap en tant que textures dans des graphes de composition de Substances.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Bitmap
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Bitmap
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---

# Bitmap

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Noeud atomique : Bitmap](../atomic-nodes.resources/comp_bitmap.png "Noeud atomique : Bitmap"){width="200px"}

<b>Entrée :</b> Noeuds atomiques

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Charge une [ressource bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) dans le graphe.

Ce nœud est utilisé pour importer un [bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#b) dans votre graphe ou pour créer un bitmap à utiliser avec les [outils de peinture bitmap](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

Il existe plusieurs façons de créer ce nœud, et toutes nécessitent que vous compreniez[la différence entre lier et importer des ressources](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md).

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="bitmap.resources/bitmap-tooltip.gif" alt="info-bulle bitmap" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Vous pouvez soit créer le nœud à partir de zéro, soit déposer un [bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#b) dans un format pris en charge dans la Vue du graphe de données.

>[!TIP]
>
> Les bitmaps 8 bits générés ou importés peuvent être peints à l&#39;aide des [outils de peinture bitmap](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) dans le dock [Vue 2D](../../../../interface/2d-view/2d-view.md).

>[!IMPORTANT]
>
> Ce nœud dépend d&#39;une ressource externe, il y a donc quelques points à garder à l&#39;esprit lorsque vous travaillez avec eux :
> 
> * Les nœuds bitmap peuvent renvoyer une couleur ou une échelle de gris, mais la couleur est définie par défaut, même si la ressource est un bitmap en niveaux de gris. Cela peut affecter les performances et la complexité du graphe. Assurez-vous donc toujours de passer en [mode colorimétrique](#parameters) « Niveaux de gris » si nécessaire.
> * La suppression d&#39;un nœud bitmap ne supprime pas la [ressource Bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) dans votre [pack](../../../../learning-tutorials/essentials/glossary/glossary.md#p). Vous devez le faire manuellement dans l&#39;[Explorateur](../../../../interface/the-explorer-window/the-explorer-window.md).
> * D&#39;autre part, soyez prudent lorsque vous supprimez une [ressource Bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) dans l&#39;Explorateur : elle fonctionnera toujours dans le graphe pour cette session, car elle est conservée dans le cache, mais elle sera marquée comme manquante la prochaine fois que vous chargerez le [package](../../../../learning-tutorials/essentials/glossary/glossary.md#p).
> * Lorsqu&#39;un graphe de Substance est [cuit](../../../../learning-tutorials/essentials/glossary/glossary.md#c), la résolution du bitmap est fixée à sa résolution à l&#39;intérieur du graphe et non en fonction de sa taille d&#39;origine. Il est recommandé de s&#39;assurer que le [paramètre de Transforme](../../../../learning-tutorials/essentials/glossary/glossary.md#b) « Taille de sortie » d&#39;un nœud Bitmap utilise la [méthode d&#39;héritage](../../../../learning-tutorials/essentials/glossary/glossary.md#i) « Absolue » et que le nœud est suivi d&#39;un nœud [2D](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md) « Relative au parent » (c&#39;est-à-dire la résolution du graphe hôte).


## Paramètres

|  |  |
| --- | --- |
| <b>Mode colorimétrique</b><br>Booléen | Détermine le type de sortie du nœud, à retourner en couleur ou en niveaux de gris. |
| <b>Chemin de ressource PKG</b><br>Chaîne | Chemin d&#39;accès à la [ressource Bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) référencée par le nœud.   Il est recommandé de ne pas taper manuellement, mais de copier une ressource de l&#39;explorateur et de la coller dans le champ de texte du paramètre, ou de glisser-déposer une ressource bitmap directement de l&#39;[Explorateur](../../../../interface/the-explorer-window/the-explorer-window.md) sur le nœud Bitmap dans le graphe. |
| <b>Mode de redimensionnement</b><br>Entier | Contrôle la taille du bitmap dans la zone de travail de sortie :<ul><li><b>Étirer :</b> Étirez l&#39;image bitmap pour remplir entièrement la zone de travail.</li><li><b>Conserver les proportions :</b> mettez l&#39;image à l&#39;échelle pour l&#39;adapter à la zone de travail tout en conservant les proportions d&#39;origine.</li><li><b>Pas de redimensionnement :</b> ne mettez pas l&#39;image bitmap à l&#39;échelle. Cette opération recadre l’image bitmap si sa taille est supérieure à celle de la zone de travail.</li></ul> |
| entier de la <b>méthode de redimensionnement</b><br> | Méthode de filtrage de l’image bitmap lorsqu’elle est redimensionnée :<ul><li><b>Lisse :</b> applique un filtrage bilinéaire pour interpoler les pixels avec leurs voisins, pour un aspect plus lisse mais plus flou.</li><li><b>Au plus proche :</b> applique la valeur du pixel le plus proche telle quelle, ce qui donne un aspect plus net mais crénelé.</li></ul> |
| entier de <b>l&#39;alignement</b><br> | Méthode de positionnement de l’image bitmap dans la zone de travail de sortie lorsqu’elle ne la remplit pas :<ul><li><b>Centré :</b> alignez le bitmap sur le centre de la zone de travail de sortie</li><li><b>En haut à gauche :</b> alignez le bitmap sur le coin supérieur gauche de la zone de travail de sortie</li></ul><i>Remarque :</i> ce paramètre est ignoré lorsque le <b>mode de redimensionnement</b> est défini sur <code>Étirer</code>. |
| <b>Couleur de remplissage</b><br>Flottant4 | Couleur utilisée pour remplir l&#39;espace vide lorsque l&#39;image bitmap ne couvre pas la totalité de la sortie.<br><br><i>Remarque :</i> ce paramètre est ignoré lorsque le <b>mode de redimensionnement</b> est défini sur <code>Étirer</code>. |


## Fonctionnalités supplémentaires

### Outils de peinture bitmap

Les bitmaps peuvent être modifiés dans Designer. En savoir plus sur les outils de modification dans [cette section](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

### contexte UDIM

Lorsque vous travaillez dans un graphe de Substance dans un environnement UDIM, les nœuds bitmap qui font référence à des ressources bitmap configurées comme modèles UDIM sélectionnent automatiquement l’image appropriée pour la Tuile UDIM active.


## Exemples

<table style="table-layout:fixed">
    <tr style="border: 0;">
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-stretch.png" class="modal-image" alt="Mode de redimensionnement : Étirer" />
            <i>Mode de redimensionnement : Étirer</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-keep-aspect-ratio.png" class="modal-image" alt="Mode de redimensionnement : conserver les proportions" />
            <i>Mode de redimensionnement : conserver les proportions</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-no-resize.png" class="modal-image" alt="Mode de redimensionnement : aucun redimensionnement" />
            <i>Mode de redimensionnement : aucun redimensionnement</i>
        </td>
    </tr>
</table>
