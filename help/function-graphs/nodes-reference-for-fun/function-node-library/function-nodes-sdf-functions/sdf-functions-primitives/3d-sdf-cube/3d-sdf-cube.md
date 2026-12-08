---
title: Cube
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Cube
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '173'
ht-degree: 3%
---

# Cube

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône de cube](./3d-sdf-cube.png "Cube")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Fonction SDF pour un cube, avec taille XYZ réglable et arrondi des bords.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Taille** *Flottant 3* | Taille du cube sur X, Y et Z.<br><br><i>Valeur par défaut : (1, 1, 1)</i> |
| **Arrondi** *Flottant* | Rayon des arcs arrondis appliqués aux bords du cube.<br><br><i>Remarque :</i> les arêtes dures peuvent apparaître à l&#39;intersection des rayons d&#39;arrondi.<br><br><i>Valeur par défaut : 0</i> |
| **Position de pivot (locale)** *Flottant 3* | Position espace monde du pivot local du cube, où (0, 0, 0) place le pivot au centre du cube.<br><br><i>Par défaut : (0, 0, -0.5)</i> |
| **Position centrale** *Flottant 3* | Position espace monde du pivot du cube.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
