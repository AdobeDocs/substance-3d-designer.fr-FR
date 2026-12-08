---
title: Union lisse
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Opérateur > Lissage Union
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 3%
---

# Union lisse

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône Union lisse](./3d-sdf-op-union-smooth.png "Union lisse")

**Entrée :** Fonction SDF > Opérateur

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Renvoie les volumes ajoutés de deux formes SDF, avec un lissage réglable des bords de leur intersection.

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
| **Smoothness** *Flottant* | Rayon de lissage, à partir des bords de l&#39;intersection.<br><br><i>Valeur par défaut : 0</i><br><br><i>Remarque :</i> les bords durs peuvent apparaître à l&#39;intersection des rayons de lissage. |
