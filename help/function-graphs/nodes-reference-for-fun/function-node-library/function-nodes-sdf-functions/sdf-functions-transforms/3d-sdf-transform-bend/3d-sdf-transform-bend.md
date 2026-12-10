---
title: Courbure (inexacte)
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Transforme > Courbure (inexact)
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '174'
ht-degree: 2%
---

# Courbure (inexacte)

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône ![Courbure (inexacte)](./3d-sdf-transform-bend.png "Courbure (inexacte)")

**Entrée :** Fonction SDF > Transformer

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Permet de plier une forme SDF autour de son axe Y local entre un point de départ et un point d&#39;arrivée formant un angle.<br><br><i>Remarque :</i>cette fonction de transformation étant inexacte, des artefacts peuvent apparaître lors de son rendu.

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
| **Angle** *Flottant* | Angle, en tours, de la rotation appliquée à la fin du pli. |
| **Démarrer** *Flottant* | Position universelle sur l’axe Z où commence la courbure. Tout le volume en dessous n&#39;est pas plié. |
| **Fin** *Flottant* | Position universelle sur l’axe Z à l’endroit où se termine le pliage. Tout le volume ci-dessus pivote uniformément selon l’angle spécifié. |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
