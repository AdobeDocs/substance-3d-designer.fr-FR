---
title: Torsion (inexacte)
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Transforme > Torsion (inexact)
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '175'
ht-degree: 2%
---

# Torsion (inexacte)

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône ![Torsion (inexacte)](./3d-sdf-transform-twist.png "Torsion (inexacte)")

**Entrée :** Fonction SDF > Transformer

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Tournez une forme SDF autour de son axe Z local entre un point de départ et un point d’arrivée, à un angle réglable.<br><br><i>Remarque :</i>comme cette fonction de transformation est inexacte, des artefacts peuvent apparaître lors du rendu.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **SDF** *Flottant* | Forme SDF d’entrée. |
| **Angle** *Flottant* | Angle, en tours, de la rotation appliquée à la fin de la torsion. |
| **Démarrer** *Flottant* | Position mondiale sur l’axe Z où commence la torsion. Tout le volume en dessous n’est pas tordu. |
| **Fin** *Flottant* | Position mondiale sur l’axe Z à l’extrémité de la torsion. Tout le volume ci-dessus pivote uniformément selon l’angle spécifié. |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
