---
title: 'Soustraction lisse '
description: 'Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Opérateur > Lissage de la soustraction '
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '118'
ht-degree: 3%
---

# Soustraction lisse

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône ![Lissage de la soustraction](./3d-sdf-op-subtraction-smooth.png "Lissage de la soustraction ")

**Entrée :** Fonction SDF > Opérateur

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Soustrait le volume de la forme SDF1 de la forme SDF2, avec un lissage réglable appliqué à l’intersection des deux.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| <b>SDF 1</b> *Flottant* | Forme SDF soustraite de. |
| <b>SDF 2</b> *Flottant* | La forme SDF est soustraite de la forme SDF 1. |
| **Smoothness** *Flottant* | Lissage appliqué à l&#39;intersection des deux formes.<br><br><i>Remarque :</i> des bords durs peuvent apparaître à l&#39;intersection des rayons de lissage. |
