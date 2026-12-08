---
title: Tore
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Torus
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 3%
---

# Tore

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône de tore](./3d-sdf-torus.png "Tore")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Une Fonction SDF pour un tore, qui est une forme formée par le balayage d&#39;un cercle mineur le long d&#39;un cercle majeur.<i>Les deux cercles ont des rayons réglables.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Rayon majeur** *Flottant* | Rayon du cercle le long duquel le disque mineur est balayé pour former la surface du tore.<br><br><i>Valeur par défaut : 0.5</i> |
| **Rayon mineur** *Flottant* | Rayon du cercle balayé le long du cercle principal pour former la surface du tore.<br><br><i>Valeur par défaut : 0.2</i> |
| **Position centrale** *Flottant 3* | Position espace monde du pivot du tore.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
