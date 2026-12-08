---
title: Echelle
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Transforme > Échelle
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '130'
ht-degree: 4%
---

# Échelle

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône ![Échelle](./3d-sdf-transform-scale.png "Échelle")

**Entrée :** Fonction SDF > Transformer

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Redimensionnement uniforme d’une forme SDF.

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
| **Échelle** *Flottant* | Facteur d&#39;échelle uniforme.<br><br><i>Par défaut : 1</i> |
| **Position de pivot** *Flottant 3* | Position espace monde du pivot local de la forme SDF, où (0, 0, 0) place le pivot au centre de la forme SDF. <br>Définit l&#39;origine de la mise à l&#39;échelle.<br><br><i>Valeur par défaut : (0, 0, 0)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
