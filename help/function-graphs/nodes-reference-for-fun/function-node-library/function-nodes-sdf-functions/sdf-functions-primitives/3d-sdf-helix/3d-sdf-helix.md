---
title: Hélice (environ)
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Hélice (approx.)
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '212'
ht-degree: 1%
---

# Hélice (environ)

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Hélice (environ) icon](./3d-sdf-helix.png "Helix (approx.)")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Fonction SDF pour une approximation d&#39;une hélice, qui est une forme formée par balayage d&#39;un cercle le long d&#39;une courbe sinueuse le long d&#39;une courbe ascendante autour d&#39;un axe.<br><br><i>Remarque :</i>Cette Fonction SDF étant une approximation, des artefacts peuvent apparaître lors de son rendu.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Rayon majeur** *Flottant* | Distance entre la courbe d&#39;enroulement et l&#39;axe.<br><br><i>Valeur par défaut : 0.4</i> |
| **Rayon mineur** *Flottant* | Rayon du cercle balayé le long de la courbe pour former la surface de l&#39;hélice.<br><br><i>Valeur par défaut : 0.1</i> |
| **Height** *Flottant* | Height Z-up de l&#39;hélice.<br><br><i>Par défaut : 0.5</i> |
| **Enroulements** *Flottant* | Nombre de fois où la courbe s&#39;enroule complètement autour de l&#39;axe par incréments de 0,5.<br>C&#39;est-à-dire, combien de fois l&#39;hélice va tourner dans un height de 0,5.<br><br><i>Par défaut : 4</i> |
| **Position centrale** *Flottant 3* | Position espace monde du pivot de l&#39;hélice.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
