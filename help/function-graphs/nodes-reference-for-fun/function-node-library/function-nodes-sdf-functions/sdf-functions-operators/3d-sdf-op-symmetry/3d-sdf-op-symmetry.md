---
title: Symétrie
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Opérateur > Symétrie
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '184'
ht-degree: 3%
---

# Symétrie

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône ![Symétrie](./3d-sdf-op-symmetry.png "Symétrie")

**Entrée :** Fonction SDF > Opérateur

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Retourne et duplique une forme SDF sur un plan de symétrie, puis renvoie l&#39;union de la forme SDF de base et de son ou ses doublons.<br>La Symétrie peut être appliquée simultanément sur n&#39;importe quel axe.

</td>
</tr>
</table>

>[!INFO]
> 
> Pour en savoir plus sur les concepts et les workflows impliquant des Fonctions SDF, consultez la page dédiée : [Utilisation des Fonctions SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entrées

| Nom | Description |
| :--- | :--- |
| **SDF** *Flottant* | Forme SDF d’entrée. |
| **Position du plan de symétrie** *Flottant 3* | Position espace monde du centre du plan de symétrie.<br>Cette position est partagée par tous les plans de symétrie si la symétrie est appliquée sur plusieurs axes.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **Axe de miroir** *Entier 3* | Définit les axes de miroir souhaités.<br><br>Par exemple, (1, 0, 0) appliquera la symétrie sur l&#39;axe X.<br><br><i>Par défaut : (1, 0, 0)</i> |
| **axe de symétrie** *Entier 3* | Définit les axes à retourner.<br><br>Par exemple, (1, 0, 0) inversera le sens de la symétrie sur l&#39;axe X.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **Prédécalage** *Flottant3* | Décalage sur les axes X, Y, Z appliqués à la forme avant l’application de l’opérateur de symétrie. |
