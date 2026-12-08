---
title: Surface d'intersection
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Opérateur > Surface d’intersection
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '106'
ht-degree: 3%
---

# Surface d&#39;intersection

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône de surface d&#39;intersection](./3d-sdf-op-intersection-surface.png "Surface d&#39;intersection")

**Entrée :** Fonction SDF > Opérateur

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Renvoie la surface de la partie d’une forme SDF de base qui est entrecoupée par une autre forme SDF, avec un thickness réglable.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **SDF de base** *Flottant* | Forme SDF sur laquelle est basée la surface obtenue. |
| **Intersection de SDF** *Flottant* | La forme SDF croise la forme SDF de base. |
| **Thickness** *Flottant* | Thickness de la surface résultante.<br><br><i>Valeur par défaut : 0.02</i> |
