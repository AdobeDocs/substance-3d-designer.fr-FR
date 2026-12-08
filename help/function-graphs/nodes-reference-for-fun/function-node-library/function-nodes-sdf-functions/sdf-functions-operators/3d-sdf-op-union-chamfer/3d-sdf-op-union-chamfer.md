---
title: Chambre de l'Union
description: Designer > graphes de composition de Substances > Référence des nœuds pour les graphes de composition de Substances > Bibliothèque de nœuds > Fonction SDF > Opérateur > Chanfrein de type Union
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 3%
---

# Chambre de l&#39;Union

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône de chanfrein d&#39;union](./3d-sdf-op-union-chamfer.png "Chanfrein d&#39;union")

**Entrée :** Fonction SDF > Opérateur

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Renvoie les volumes ajoutés de deux formes SDF, avec un volume supplémentaire de rayon réglable le long des arêtes de leur intersection.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| <b>SDF 1</b> *Flottant* | Première forme SDF. |
| <b>SDF 2</b> *Flottant* | Deuxième forme SDF. |
| **Rayon** *Flottant* | Rayon du volume ajouté le long des bords de l&#39;intersection des formes.<br><br><i>Valeur par défaut : 0</i> |
