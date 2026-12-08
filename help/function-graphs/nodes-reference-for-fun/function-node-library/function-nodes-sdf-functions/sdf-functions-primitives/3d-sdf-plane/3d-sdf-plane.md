---
title: Plan
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Plan
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '156'
ht-degree: 3%
---

# Plan

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône de plan](./3d-sdf-plane.png "Plan")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Fonction SDF pour un plan d&#39;orientation, de position et de taille réglables.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Normal** *Flottant 3* | Vecteur de normale de l&#39;espace monde du plan qui contrôle son orientation.<br>Le vecteur est normalisé.<br><br><i>Par défaut : (0, 0, 1)</i> |
| **Taille** *Flottant 2* | Taille du plan en X et Y.<br><br><i>Par défaut : (1, 1)</i> |
| **Thickness** *Flottant* | Thickness du plan, appliqué dans toutes les directions.<br>Le plan est arrondi lorsque le thickness est augmenté.<br><br><i>Par défaut : 0</i> |
| **Position centrale** *Flottant 3* | Position espace monde du pivot du plan.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
