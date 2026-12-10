---
title: Coquille
description: Designer > graphes de composition de Substances > Référence des nœuds pour les graphes de composition de Substances > Bibliothèque de nœuds > Fonction SDF > Opérateur > Coque
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 6%
---

# Coquille

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône ![Shell](./3d-sdf-op-shell.png "Shell")

**Entrée :** Fonction SDF > Opérateur

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Crée une forme SDF creuse, avec un thickness réglable pour l’enveloppe résultante.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :-- | :-- |
| **SDF** *Flottant* | Forme SDF d’entrée. |
| **Thickness** *Flottant* | Le thickness de la coque, appliqué à la fois vers l&#39;intérieur et vers l&#39;extérieur.<br>Le shell est arrondi lorsque le thickness est augmenté.<br><br><i>Par défaut : 0.02</i> |
