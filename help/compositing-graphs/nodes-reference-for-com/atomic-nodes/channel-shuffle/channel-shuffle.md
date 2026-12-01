---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/channel-shuffle.html"
breadcrumb-title: ""
description: Utilisez le nœud Permutation de canaux pour réorganiser les couches de couleur dans les textures de création d’effets de couleur et de permutation de couches.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Channels shuffle
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Permutation de canaux
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '267'
ht-degree: 7%
---

# Permutation de canaux

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Noeud atomique : Permutation de canaux](../atomic-nodes.resources/comp_shuffle.png "Noeud atomique : Permutation de canaux"){width="200px"}

<b>Entrée :</b> Noeuds atomiques

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Réorganise les canaux de couleur d’une ou deux images d’entrée dans l’image de sortie.

Par exemple, prend deux entrées et vous permet de renvoyer une sortie où l’un des Canaux Alphas, rouge, vert et bleu est permuté ou défini sur l’un des canaux de l’entrée.

Il vous permet essentiellement de compresser et d&#39;échanger les canaux de RGB de n&#39;importe quelle manière possible. Les entrées de niveaux de gris sont traitées comme si elles étaient en couleur : le rouge, le vert, le bleu et l’Alpha renvoient tous les mêmes valeurs.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="channel-shuffle.resources/channels-shuffle-tooltip.gif" alt="info-bulle de réorganisation des canaux" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

La fonctionnalité Réorganisation des canaux offre des options de base, mais dans la plupart des cas de packing de canaux ou d&#39;entrelacement et de définition des Canaux Alphas, il est plus rapide d&#39;utiliser la [fusion RVBA](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/rgba-merge/rgba-merge.md), le [fractionnement RVBA](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/rgba-split/rgba-split.md), la [fusion d&#39;Alpha](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-merge/alpha-merge.md) et le [fractionnement d&#39;Alpha](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md). Ils sont configurés pour effectuer des actions par défaut qui ne nécessitent pas de modifier plusieurs paramètres et de convertir ensuite en niveaux de gris. Si vous recherchez une version plus avancée avec davantage d&#39;options de fusion, consultez le [Mélangeur de couches](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/channel-mixer/channel-mixer.md).



## Paramètres

|  |  |
| --- | --- |
| <b>Canal rouge</b> *Entier* | Choisissez le canal source à insérer dans la couche rouge de l’image de sortie. |
| <b>Canal vert</b> *Entier* | Choisissez le canal source à insérer dans la couche verte de l’image de sortie. |
| <b>Canal bleu</b> *Entier* | Choisissez le canal source à insérer dans la couche bleue de l’image de sortie. |
| <b>Canal Alpha</b> *Entier* | Choisissez le canal source à insérer dans le Canal Alpha de l’image de sortie. |

## Connecteurs d’entrée

|  |  |
| --- | --- |
| <b>Entrée 1</b> *Couleurs/Niveaux de gris* PRINCIPAUX | Image d&#39;entrée principale. |
| <b>Entrée 2</b> *Couleur/Niveaux De Gris* | Image d&#39;entrée secondaire. |


## Exemples

*Bientôt disponible.*
