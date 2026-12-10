---
title: Allongé
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Transforme > Allongé
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '134'
ht-degree: 2%
---

# Allongé

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône ![Allongement](./3d-sdf-transform-elongate.png "Allongement")

**Entrée :** Fonction SDF > Transformer

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Allongez une forme SDF à partir d’une position réglable.<br>Étend de manière linéaire et efficace le volume d&#39;une forme SDF à partir d&#39;une tranche réglable.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **SDF** *Flottant* | Forme SDF d’entrée. |
| **Allongement** *Flottant 3* | La longueur d&#39;allongement sur les axes X, Y, Z. |
| **Position centrale** *Flottant 3* | Position espace monde à partir de laquelle la forme sera allongée.<br>C&#39;est-à-dire, la position de la tranche étant allongée. |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
