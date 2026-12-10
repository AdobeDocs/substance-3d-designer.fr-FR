---
title: Arrondi
description: Designer > graphes de composition de Substances > Référence des nœuds pour les graphes de composition de Substances > Bibliothèque de nœuds > Fonction SDF > Opérateur > Arrondi
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '87'
ht-degree: 4%
---

# Arrondi

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône d&#39;arrondi](./3d-sdf-op-rounding.png "Arrondi")

**Entrée :** Fonction SDF > Opérateur

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Développe une forme SDF, la gonfle et lisse ses bords nets.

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
| **Rayon** *Flottant* | Rayon des arcs arrondis appliqués aux bords de la forme.<br><br><i>Remarque :</i> les arêtes dures peuvent apparaître à l&#39;intersection des rayons d&#39;arrondi.<br><br><i>Valeur par défaut : 0.05</i> |
