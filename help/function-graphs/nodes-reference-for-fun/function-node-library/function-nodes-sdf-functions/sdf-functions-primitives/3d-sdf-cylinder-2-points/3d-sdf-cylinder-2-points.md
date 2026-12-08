---
title: Cylindre 2 points
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Cylindre 2 points
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 2%
---

# Cylindre 2 points

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône ![Cylindre 2 points](./3d-sdf-cylinder-2-points.png "Cylindre 2 points")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Une Fonction SDF pour un barillet de rayon réglable défini par les positions de ses disques de départ et d&#39;arrivée.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Démarrer** *Flottant3* | Position du disque de démarrage du cylindre.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **Fin** *Flottant 3* | Position du disque d&#39;extrémité du cylindre.<br><br><i>Par défaut : (0, 0, 1)</i> |
| **Rayon** *Flottant* | Rayon du cylindre.<br><br><i>Par défaut : 0.25</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
