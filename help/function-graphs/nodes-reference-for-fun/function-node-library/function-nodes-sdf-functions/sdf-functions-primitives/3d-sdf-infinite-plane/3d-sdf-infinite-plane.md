---
title: Plan infini
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Plan infini
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '138'
ht-degree: 2%
---

# Plan infini

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône de plan infini](./3d-sdf-infinite-plane.png "Plan infini")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Une Fonction SDF pour un plan infini d&#39;orientation et de position réglables.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Normal** *Flottant 3* | Vecteur de normale de l&#39;espace monde du plan infini, qui contrôle son orientation.<br>Le vecteur est normalisé.<br><br><i>Par défaut : (0, 0, 1)</i> |
| **Position centrale** *Flottant* | Position espace monde du pivot du plan, en tant que distance par rapport à l&#39;origine universelle le long de la normale du plan.<br><br><i>Par défaut : 0</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
