---
title: Ellipsoïde
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Ellipsoïde
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '120'
ht-degree: 3%
---

# Ellipsoïde

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône d&#39;ellipsoïde](./3d-sdf-ellipsoid.png "Ellipsoïde")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Fonction SDF d’un ellipsoïde, qui est une forme arrondie de rayon tridimensionnel réglable.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Rayon** *Flottant 3* | Rayon de l&#39;ellipsoïde en X, Y et Z.<br><br><i>Valeur par défaut : (0,35, 0,35, 0,5)</i> |
| **Position centrale** *Flottant 3* | Position espace monde du pivot de l&#39;ellipsoïde.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
