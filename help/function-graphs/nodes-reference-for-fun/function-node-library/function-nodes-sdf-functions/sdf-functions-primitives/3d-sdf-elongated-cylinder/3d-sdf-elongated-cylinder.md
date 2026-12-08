---
title: Cylindre allongé
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Cylindre allongé
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '198'
ht-degree: 2%
---

# Cylindre allongé

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône de cylindre allongé](./3d-sdf-elongated-cylinder.png "Cylindre allongé")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

L&#39;invention concerne une Fonction SDF pour cylindre allongé de longueur, de rayon et d&#39;arrondi réglables.<br>Le cylindre allongé résulte du pontage de deux cylindres.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Height** *Flottant* | Height Z-up des cylindres de début et d&#39;extrémité par rapport à leur socle.<br><br><i>Valeur par défaut : 0.5</i> |
| **Rayon** *Flottant* | Rayon des cylindres de début et de fin.<br><br><i>Valeur par défaut : 0.5</i> |
| **Arrondi** *Flottant* | Rayon des arcs arrondis appliqués aux bords du cylindre allongé.<br><br><i>Remarque :</i> les arêtes dures peuvent apparaître à l&#39;intersection des rayons d&#39;arrondi.<br><br><i>Valeur par défaut : 0</i> |
| **Position centrale** *Flottant 3* | Position espace monde du pivot du cylindre allongé.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **Distance d&#39;allongement** *Flottant* | Distance le long de laquelle le cylindre de départ est allongé.<br>C&#39;est-à-dire la distance entre les centres des cylindres de départ et d&#39;arrivée.<br><br><i>Par défaut : 0.5</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
