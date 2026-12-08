---
title: Cône
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Cône
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '125'
ht-degree: 4%
---

# Cône

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône ![Cône](./3d-sdf-cone.png "Cône")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

L&#39;invention concerne une Fonction SDF pour un cône d&#39;height, rayon et position réglables.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Rayon** *Flottant* | Rayon de la base du cône.<br><br><i>Valeur par défaut : 0,5</i> |
| **Height** *Flottant* | Height Z-up de l&#39;apex du cône à partir de sa base.<br><br><i>Valeur par défaut : 1</i> |
| **Position centrale** *Flottant 3* | Position espace monde du pivot du cône.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
