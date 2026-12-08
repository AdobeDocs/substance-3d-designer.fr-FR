---
title: Capsule
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Capsule
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 3%
---

# Capsule

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône ![Capsule](./3d-sdf-capsule.png "Capsule")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Une Fonction SDF pour une capsule de longueur et de rayon réglables.<br>La capsule résulte du pontage de deux sphères.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Démarrer** *Flottant3* | Position de la sphère de départ.<br><br><i>Valeur par défaut : (0, 0, 0)</i> |
| **Fin** *Flottant 3* | Position de la sphère d&#39;extrémité.<br><br><i>Valeur par défaut : (0, 0, 1)</i> |
| **Rayon** *Flottant* | Rayon des sphères de début et de fin.<br><br><i>Valeur par défaut : 0.25</i> |
| <b>Commencer/terminer au bout</b> *Booléen* | Contrôle si les positions <b>Début</b> et <b>Fin</b> doivent être aux extrémités des sphères.<br>Autrement dit, contrôle si l&#39;height de la capsule doit inclure le rayon des sphères.<br><br><i>Valeur par défaut : False</i> |
| **Position centrale** *Flottant 3* | Position espace monde du pivot de la capsule.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
