---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/pixel-processor.html"
breadcrumb-title: ""
description: Utilisez le nœud Processeur de pixels pour traiter des pixels individuels à l’aide d’expressions personnalisées pour une manipulation avancée des textures.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Pixel processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Processeur de pixels
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '359'
ht-degree: 1%
---

# Processeur de pixels

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Noeud atomique : Processeur de pixels](../atomic-nodes.resources/comp_pixelprocessor.png "Noeud atomique : Processeur de pixels"){width="200px"}

<b>Entrée :</b> Noeuds atomiques

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Génère une image où la valeur de chaque pixel est le résultat du [graphe de fonction de Substance](../../../../function-graphs/the-function-graph/the-function-graph.md) spécifié.

Le Processeur de pixels vous permet d’exécuter une fonction personnalisée pour chaque pixel renvoyé en sortie, sur une entrée facultative.

C&#39;est de loin le nœud le plus polyvalent, car il permet d&#39;exécuter n&#39;importe quelle opération mathématique et de retourner des résultats à l&#39;intérieur de votre graphe.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="pixel-processor.resources/pixel-processor-tooltip.gif" alt="info-bulle du processeur de pixels" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Comme pour [FX-Map](../../../../function-graphs/fxmaps/fxmaps.md), il nécessite la configuration de la fonctionnalité interne pour effectuer toute opération. Le Processeur de pixels diffère de FX-Map par le fait qu’il ne se concentre pas sur le placement de motifs, plusieurs fonctions contrôlant la forme et le placement des motifs. Au lieu de cela, une seule fonction est exécutée en parallèle pour chaque pixel, chaque pixel ignorant les résultats de calcul de ses voisins.

Le Processeur de pixels est similaire au [Processeur de valeurs](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md), qui s&#39;exécute sur des valeurs uniques et peut fournir une optimisation agréable par rapport au Processeur de pixels.

Pour toute personne habituée à créer des fonctions [shader](../../../../learning-tutorials/essentials/glossary/glossary.md#s) dans des éditeurs basés sur les nœuds, le Processeur de pixels doit offrir un environnement familier.

>[!TIP]
>
> Consultez la section [Exemples de projets](#sample-projects) ci-dessous pour prendre en main les Processeurs de pixels et les [graphes de fonction de Substance](../../../../function-graphs/the-function-graph/the-function-graph.md).
> Travailler avec ce type de graphe et effectuer des opérations mathématiques est obligatoire pour obtenir n&#39;importe quoi de ce nœud.
>
> Le nœud [Processeur de valeurs](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) est également un bon point de départ pour en savoir plus sur .
> 
> Nous vous recommandons également de vous familiariser avec le concept des [UV](../../../../learning-tutorials/essentials/glossary/glossary.md#u), de l&#39;[échantillonnage de textures](../../../../learning-tutorials/essentials/glossary/glossary.md#t) et des vecteurs.


## Paramètres

|  |  |
| --- | --- |
| <b>Mode colorimétrique</b> *Booléen* | Permet de basculer entre une image en niveaux de gris et une image en couleur. |
| <b>Par fonction de pixel</b> *Flottant/Flottant 4* | [graphe de fonction de Substance](../../../../function-graphs/the-function-graph/the-function-graph.md) évalué par pixel dans l&#39;image de sortie.   Utilisez le nœud [Get Flottant 2](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md) défini sur la variable <b>$pos</b> pour accéder à la position [normalisée](../../../../learning-tutorials/essentials/glossary/glossary.md#n) du pixel actif. |

## Connecteurs d’entrée

|  |  |
| --- | --- |
| <b>Image d&#39;entrée #</b> *Niveaux de gris/Couleur* | Utilisez un nœud [Échantillon de couleur](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) ou [Échantillon de niveaux de gris](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) pour accéder aux valeurs dans l&#39;entrée de l&#39;index spécifié. |


## Exemples

*Bientôt disponible.*


## Exemples de projets

<table style="border: 0">
{{sample-pixel-processor}}
{{sample-pixel-processor-convolution}}
{{sample-pixel-processor-loop}}
{{sample-functions-in-sbs-graphs}}
</table>
