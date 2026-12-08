---
title: Faire pivoter
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Transforme > Rotation
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '289'
ht-degree: 2%
---

# Faire pivoter

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône Rotation](./3d-sdf-transform-rotate.png "Rotation")

**Entrée :** Fonction SDF > Transformer

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Faire pivoter une forme SDF autour d’un ou plusieurs axes à partir d’un point de pivot réglable, tour à tour.<br>Utilisez l&#39;assistant <b>Transformer le pivot</b> de la <b>Visionneuse 3D</b> pour visualiser la rotation effectuée.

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
| **Angle** *Flottant* | Angle, en tours, auquel la forme SDF est tournée.<br><br>L&#39;angle est visualisé par un cercle dans l&#39;assistant <b>pivot de Transforme</b> de la <b>visionneuse 3D</b>. Alignez la caméra pour voir la flèche <b>Axe</b> au centre de ce cercle afin de voir clairement l&#39;angle de votre rotation comme une fraction de tour.<br><br><i>Par défaut : 0</i> |
| **Axe** *Flottant 3* | Vecteur normalisé définissant l&#39;axe autour duquel la forme SDF est pivotée.<br>Par ex. (0, 1, 0) fera pivoter la forme SDF autour de l’axe Y de son point pivot local.<br><br>L&#39;axe est visualisé par une flèche dans l&#39;assistant <b>Transformer le pivot</b> de la <b>Visionneuse 3D</b>. La couleur de la flèche est mappée sur les composants XYZ de ce vecteur.<br><br><i>Valeur par défaut : (0, 1, 0)</i> |
| **Position de pivot** *Flottant 3* | Position espace monde du pivot local de la forme SDF, où (0, 0, 0) place le pivot au centre de la forme SDF. Définit l’origine de la rotation.<br><br>Le pivot est visualisé par le début de la flèche dans l&#39;assistant <b>Transformer le pivot</b> de la <b>Visionneuse 3D</b>. |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
