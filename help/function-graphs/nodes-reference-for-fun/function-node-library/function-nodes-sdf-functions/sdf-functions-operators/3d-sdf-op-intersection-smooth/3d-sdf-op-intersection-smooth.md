---
title: Lissage de l’intersection
description: Designer > graphes de composition de Substances > Référence des nœuds pour les graphes de composition de Substances > Bibliothèque de nœuds > Fonction SDF > Opérateur > Lissage d’intersection
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '116'
ht-degree: 3%
---

# Lissage de l’intersection

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône d&#39;intersection lisse](./3d-sdf-op-intersection-smooth.png "Intersection lisse")

**Entrée :** Fonction SDF > Opérateur

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Renvoie le volume commun à deux formes SDF, c’est-à-dire le volume créé à l’endroit où deux formes se chevauchent, avec un lissage réglable des bords de leur intersection.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **SDF 1** *Flottant* | Première forme SDF. |
| **SDF 2** *Flottant* | Deuxième forme SDF. |
| **Smoothness** *Flottant* | Smoothness des arêtes à l&#39;intersection des deux formes SDF.<br><br><i>Remarque :</i> des arêtes dures peuvent apparaître à l&#39;intersection des rayons de lissage.<br><br><i>Par défaut : 0</i> |
