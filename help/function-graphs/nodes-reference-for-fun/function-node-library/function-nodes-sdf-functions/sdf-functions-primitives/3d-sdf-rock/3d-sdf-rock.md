---
title: Rock
description: Designer > graphes de composition de Substances > Référence des nœuds pour les graphes de composition de Substances > Bibliothèque de nœuds > Fonction SDF > Primitive > Roche
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 2%
---

# Rock

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône de rocher](./3d-sdf-rock.png "Rock")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Une Fonction SDF pour une forme de roche paramétrique et aléatoire, construite avec des Fonctions SDF.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| <b>Max. facettes</b> *Entier* | Nombre maximal de facettes de la roche (jusqu&#39;à 32).<br><br><i>Valeur par défaut : 8</i> |
| **Smoothness** *Flottant* | Rayon des arcs arrondis appliqués aux bords de la roche.<br><br><i>Valeur par défaut : 0</i> |
| **Aléatoire** *Flottant* | Variation l’orientation et la distance des faces au centre.<br>Par conséquent, plus les valeurs sont élevées, plus la roche est petite.<br><br><i>Valeur par défaut : 0</i> |
| **Semence** *Flottant* | Valeur initiale pour le paramètre <b>Aléatoire</b>.<br><br><i>Valeur par défaut : 0</i> |
| **Échelle** *Flottant* | Échelle globale de la forme de la roche.<br>Appliqué après <b>Aléatoire</b> et avant <b>Smoothness</b>.<br><br><i>Par défaut : 0.5</i> |
| **Position centrale** *Flottant 3* | Position espace monde du pivot de la roche.<br><br><i>Par défaut : (0, 0, 0.5)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
