---
title: Cône coiffé
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Primitive > Cône coiffé
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '145'
ht-degree: 2%
---

# Cône coiffé

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône coiffé](./3d-sdf-capped-cone.png "Cône coiffé")

**Entrée :** Fonction SDF > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

L&#39;invention concerne une Fonction SDF pour un cône coiffé de rayons de base et de sommet réglables.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **Base de rayon** *Flottant* | Rayon de la base du cône coiffé.<br><br><i>Valeur par défaut : 0.5</i> |
| **Rayon supérieur** *Flottant* | Rayon du cône coiffé.<br><br><i>Valeur par défaut : 0.2</i> |
| **Height** *Flottant* | Height Z-up du cône coiffé à partir de sa base.<br><br><i>Valeur par défaut : 1</i> |
| **Position centrale** *Flottant 3* | Position espace monde du pivot du cône coiffé.<br><br><i>Valeur par défaut : (0, 0, 0)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
