---
title: Définir la métallisation
description: Définissez la métallisation du matériau d’une scène SDF.
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 4%
---

# Définir la métallisation

<table style="border: 0">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icône Définir le caractère métallique](set-metalness.png "Définir le caractère métallique")

**Entrée :** Fonctions 3D > Matériau

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Définissez la métallisation du matériau d’une scène SDF.

Cette valeur peut ensuite être récupérée pour toutes les formes SDF éclaboussées dans la sortie *SDF metalness* de [Shape splatter v2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md).

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
|--------------------------|-----------------------------|
| **scène SDF** *Flottant* | Scène SDF d’entrée. |
| **Métallique** *Flottant* | Valeur de métal à définir. |
