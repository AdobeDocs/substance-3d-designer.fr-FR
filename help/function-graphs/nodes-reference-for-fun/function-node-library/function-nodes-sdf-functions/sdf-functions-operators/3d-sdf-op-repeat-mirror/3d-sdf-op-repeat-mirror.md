---
title: Répétition de la plage de symétrie
description: Designer > graphes de composition de Substance > Référence des nœuds pour les graphes de composition de Substance > Bibliothèque de nœuds > Fonction SDF > Opérateur > Répéter la plage de symétrie
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '248'
ht-degree: 1%
---

# Répétition de la plage de symétrie

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Icône ![Répéter la plage miroir](./3d-sdf-op-repeat-mirror.png "Répéter la plage miroir")

**Entrée :** Fonction SDF > Opérateur

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Permet de dupliquer une forme SDF et de la dupliquer autant de fois qu’il le faut à l’espacement normal dans les axes positifs ou négatifs X, Y et Z.<br>Chaque fois que cet opérateur répète une forme, il la reflète également. Cela entraîne visuellement une alternance entre l’orientation d’origine de la forme et une copie inversée.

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
| **Quantité +** *Entier 3* | Nombre de doublons le long des axes positifs X, Y, Z.<br><br><i>Par défaut : (2, 0, 0)</i> |
| **Quantité -** *Entier 3* | Nombre de doublons le long des axes négatifs X, Y, Z.<br><br><i>Valeur par défaut : (2, 0, 0)</i> |
| **Espacement</b> *Flottant3* | Espace monde entre chaque duplicata.<br><br>L&#39;espacement est visualisé par un assistant cubique, dont la taille correspond à l&#39;espace entre les doublons dans les directions X, Y et Z. L&#39;espacement commence à la position <b>Origine** et est augmenté symétriquement à partir de celle-ci.<br><br><i>Par défaut : (2, 2, 2)</i> |
| **Position d&#39;origine** *Flottant3* | Définit le centre de la forme SDF qui sera dupliquée.<br><br>La position d&#39;origine est visualisée par la position centrale de l&#39;assistant cubique.<br><br><i>Par défaut : (0, 0, 0)</i> |
| **P** *Flottant 3* | Position espace monde transformée. Utilisez cette entrée pour appliquer des transformations supplémentaires à l&#39;aide des nœuds <b>Décalage P</b> et <b>Rotation P</b>.<br><br><i>Par défaut : position de l&#39;espace monde non transformé.</i> |
