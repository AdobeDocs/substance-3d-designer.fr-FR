---
title: Cône coiffé de 2 points
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Cône fermé 2 points
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 2%
---

# Cône coiffé de 2 points

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône coiffé de 2 points![Icône coiffé de 2 points](./3d-sdf-capped-cone-2-points.png "2 points")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Fonction SDF d’un cône coiffé défini par les positions de son embase et de son sommet.<br>La base et le haut ont des rayons réglables.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Base de position** *Flottant 3* | Position de la base du cône coiffé.<br><br><i>Valeur par défaut : (0, 0, 0)</i> |
| **Positionner en haut** *Flottant 3* | Position du sommet du cône coiffé.<br><br><i>Par défaut : (0, 0, 1)</i> |
| **Base de rayon** *Flottant* | Rayon de la base du cône coiffé.<br><br><i>Valeur par défaut : 0.5</i> |
| **Rayon supérieur** *Flottant* | Rayon du cône coiffé.<br><br><i>Valeur par défaut : 0.2</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
