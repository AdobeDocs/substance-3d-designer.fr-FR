---
title: Définir le matériau
description: Définissez la base color, la rugosité et la métallisation du matériau d'une scène SDF.
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '113'
ht-degree: 7%
---

# Définir le matériau

<table style="border: 0">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône Définir le matériau](set-material.png "Définir le matériau")

<b>Entrée :</b> Fonction 3D > Matériau

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Définissez la base color, la rugosité et la métallisation du matériau d&#39;une scène SDF.

Ces valeurs peuvent ensuite être récupérées pour toutes les formes SDF éclaboussées dans les sorties de l&#39;[éclaboussure de forme v2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md).

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
|----------------------------|----------------------------------|
| **scène SDF** *Flottant* | Scène SDF d’entrée. |
| **Base color** *Flottant 3* | Valeur de base color du RGB à définir. |
| **Métallique** *Flottant* | Valeur de métal à définir. |
| **Rugosité** *Flottant* | Valeur de rugosité à définir. |
