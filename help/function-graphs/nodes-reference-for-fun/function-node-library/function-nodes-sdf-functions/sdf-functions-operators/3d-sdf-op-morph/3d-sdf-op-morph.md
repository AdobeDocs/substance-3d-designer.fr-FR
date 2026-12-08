---
title: Morphe
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Opérateur > Morphe
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '104'
ht-degree: 3%
---

# Morphe

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône de morphe](./3d-sdf-op-morph.png "Morphe")

**Entrée :** Fonction SDF > Opérateur

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Renvoie l’interpolation linéaire entre une forme SDF de base et une forme SDF cible en fonction d’un facteur de mélange réglable.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **SDF de base** *Flottant* | Forme SDF de base. |
| **Cible SDF** *Flottant* | Forme SDF cible. |
| **Facteur de mélange** *Flottant* | Facteur de mélange utilisé pour transformer les formes d’entrée, où 0 est la forme de base et 1 la forme cible. |
