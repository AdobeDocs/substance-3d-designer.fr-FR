---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/constant-nodes.html"
breadcrumb-title: ""
description: Accédez à des nœuds constants dans les graphes de fonction Substance 3D Designer pour définir des valeurs et des paramètres constants.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Constant
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Constante
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '582'
ht-degree: 0%
---

# Constante

Les nœuds constants permettent de créer une valeur statique utilisable dans les graphes de fonction de Substance. Contrairement aux [variables](../../../../function-graphs/variables/variables.md), elles ne peuvent pas être modifiées en externe.

En outre, cette page fournit des informations supplémentaires pour chaque type de données et cas d’utilisation courants.

## Entiers

Les entiers constants génèrent des nombres entiers et ont un pas de 1.

[Ils peuvent être convertis en Flottant](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md), ce qui est recommandé lors de toute opération plus complexe que les ajouts, les soustractions et les comparaisons simples.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![icône de type d&#39;Entier](constant-nodes.resources/fn-constant-integer.png "icône de type d&#39;Entier")

</td>
<td width="80%" style="border: 0;" valign="top">

**Entier**

Un entier a un seul composant. Il est utile comme index pour effectuer des sélections, par exemple :

* Sélection d’une option présentée à l’utilisateur sous forme de menu déroulant. (Voir « Liste déroulante » dans [cette page](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md))
* Sélection de l&#39;entrée d&#39;un nœud [commutateur multiple](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md).

>[!IMPORTANT]
>
> **Les entiers négatifs** dans les fonctions de paramètre ne sont *pas pris en charge*. Voir [cette page](../../../../technical-issues/parameters-not-working/parameters-not-working-as-expected.md) dans la section « Problèmes techniques » pour une solution.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

Icône de type ![Entier 2](constant-nodes.resources/fn-constant-integer2.png "Entier 2")

</td>
<td width="80%" style="border: 0;" valign="top">

**Entier 2**

Un nœud Entier 2 génère un vecteur d&#39;entier statique à 2 composants avec `(X, Y)` composants.\
Il est utilisé par exemple pour définir les répétitions 2D X et Y dans un [Tile Generator](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/tile-generator/tile-generator.md).

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

Icône de type ![Entier 3](constant-nodes.resources/fn-constant-integer3.png "Entier 3")

</td>
<td width="80%" style="border: 0;" valign="top">

**Entier 3**

Un nœud Entier 3 génère un vecteur d&#39;entier statique à 3 composants avec `(X, Y, Z)` composants.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

Icône de type ![Entier 4](constant-nodes.resources/fn-constant-integer4.png "Entier 4")

</td>
<td width="80%" style="border: 0;" valign="top">

**Entier 4**

Un nœud Entier 4 génère un vecteur d&#39;entier statique à 4 composants avec `(X, Y, Z, W)` composants.

</td>
</tr>
</table>

## Flottants

Les Flottants constants génèrent des nombres à fractions et non des nombres entiers, ce qui signifie qu’ils auront toujours des valeurs après le signe décimal et peuvent entrer ou diminuer par incréments inférieurs à 1. (Par défaut : 0,01)

[Les Flottants peuvent être convertis en Entiers](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md), mais ils seront arrondis à l&#39;Entier supérieur ou inférieur le plus proche, ce qui signifie que les données et l&#39;exactitude sont perdues.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

Icône ![Type de Flottant](constant-nodes.resources/fn-constant-float.png "Icône Type de Flottant")

</td>
<td width="80%" style="border: 0;" valign="top">

**Flottant**

Un Flottant, a un seul composant, le (1) est omis du nom par souci de brièveté. Le flottant est très courant et utilisé pour toute valeur nécessitant un contrôle précis sous la forme d’un curseur ou d’un angle.\
Vous pouvez le trouver dans presque tous les paramètres de Node. Il s’agit également du type de données préféré pour une valeur en niveaux de gris !

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

Icône de type ![Flottant 2](constant-nodes.resources/fn-constant-float2.png "Flottant 2")

</td>
<td width="80%" style="border: 0;" valign="top">

**Flottant 2**

Un nœud Flottant 2 génère un vecteur de Flottant statique à 2 composants. Les composants sont nommés `X, Y`.\
Il est utilisé pour [échantillonner les coordonnées](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) et pour [décalages de transformation](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/transforms.md)

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

Icône de type ![Flottant 3](constant-nodes.resources/fn-constant-float3.png "Flottant 3")

</td>
<td width="80%" style="border: 0;" valign="top">

**Flottant3**

Un nœud Flottant 3 génère un vecteur de Flottant statique à 3 composants. Les composants sont nommés `X,Y,Z`.\
Il est principalement utilisé pour représenter les [coordonnées d&#39;échelle 3D](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/cube-3d/cube-3d.md) et comme moyen plus simple de stocker des couleurs sans données d&#39;Alpha.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

Icône de type ![Flottant 4](constant-nodes.resources/fn-constant-float4.png "Flottant 4")

</td>
<td width="80%" style="border: 0;" valign="top">

**Flottant4**

Un Flottant 4 génère un vecteur de Flottant statique à 4 composants. Les composants sont nommés `X,Y,Z,W`.\
Il s&#39;agit de la méthode préférée pour stocker et définir des [informations de couleur, où les données XYZW représentent des valeurs RGBA.](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md)

</td>
</tr>
</table>

## Autres

Deux types de données supplémentaires existent dans les graphes de fonction de Substance de données : booléens et chaînes. Des chaînes ont été introduites parallèlement au nœud [Texte](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md) dans Designer version 6.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

Icône ![Booléen](constant-nodes.resources/fn-constant-boolean.png "Booléen")

</td>
<td width="80%" style="border: 0;" valign="top">

**Booléen**

Un Booléen est le type de données le plus simple qui soit, ne connaissant que deux états : `True` ou `False`, `1` ou `0`.\
Elle est représentée par la couleur blanche. Il n&#39;est pas possible d&#39;effectuer un échange entre Booléen et Entier sans [Converti](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md) ou en utilisant [des nœuds logiques](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md).

C&#39;est un excellent moyen de contrôler le flux d&#39;une fonction ou d&#39;un graphe, à l&#39;aide d&#39;un [nœud If/Else](../control-nodes/control-nodes.md#ifelse).

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icône de type de chaîne](constant-nodes.resources/fn-constant-string.png "Icône de type de chaîne")

</td>
<td width="80%" style="border: 0;" valign="top">

**Chaîne**

Un nœud String génère une String statique, c&#39;est-à-dire une partie de texte.\
En général, il ne peut pas être beaucoup utilisé conjointement avec d&#39;autres noeuds de fonction. Son objectif principal est de fonctionner comme une sortie finale pour le [nœud de texte](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md).

</td>
</tr>
</table>
