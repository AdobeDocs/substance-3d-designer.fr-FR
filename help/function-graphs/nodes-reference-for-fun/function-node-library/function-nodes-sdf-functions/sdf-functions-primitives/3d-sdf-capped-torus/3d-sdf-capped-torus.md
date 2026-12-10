---
title: Torus coiffé
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Tore coiffé
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '236'
ht-degree: 1%
---

# Torus coiffé

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône de tore coiffé](./3d-sdf-capped-torus.png "Tore coiffé")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Une Fonction SDF pour un tore coiffé, où le balayage du petit cercle le long d&#39;un grand cercle peut être coiffé à un angle.<br>Les deux cercles ont des rayons réglables.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Rayon majeur** *Flottant* | Rayon du cercle principal le long duquel le cercle secondaire est balayé pour former la surface du tore.<br><br><i>Valeur par défaut : 0.5</i> |
| **Rayon mineur** *Flottant* | Rayon du petit cercle balayé le long du grand cercle pour former la surface du tore.<br><br><i>Valeur par défaut : 0.2</i> |
| **Angle** *Flottant* | Angle central, à tour de rôle, définissant l&#39;arc de rognage du cercle principal le long duquel le cercle secondaire ne sera pas balayé.<br><br><i>Par défaut : 0.75</i> |
| **Décalage de l&#39;angle** *Flottant* | Décalage, le long du rayon principal, de l&#39;arc de raccord le long duquel le cercle secondaire ne sera pas balayé.<br><br><i>Valeur par défaut : 0</i> |
| **Symétrique** *Booléen* | Détermine si l&#39;arc de raccord doit être dessiné dans une ou deux directions.<br><br><i>Valeur par défaut : True</i> |
| **Position centrale** *Flottant 3* | Position espace monde du pivot du tore coiffé.<br><br><i>Valeur par défaut : (0, 0, 0.5)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
