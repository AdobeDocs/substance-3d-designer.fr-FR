---
hold: true
title: Importation de fichiers Illustrator
description: Designer > Ressources > Importation de fichiers Illustrator
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 0%
---

# Importation de fichiers Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="ai-artboard-resource.resources/ai-filetype-icon.png" alt="Icône de fichier Adobe Illustrator">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer prend en charge l&#39;extraction des plans de travail des fichiers Adobe Illustrator (`.ai`) dans [ressources bitmap](../../resources/bitmap-resource/bitmap-resource.md).

Les [plans de travail](https://helpx.adobe.com/fr/illustrator/desktop/create-manage-artboards/add-edit-artboards/introduction-to-artboards.html) sont les zones de travail individuelles d’un fichier Illustrator. Chaque plan de travail est extrait dans une ressource bitmap distincte.

</td>
</tr>
</table>

>[!NOTE]
>
> Cette fonction n&#39;est pas disponible sous Linux.\
> Sur cette plateforme, les fichiers `.ai` sont importés en tant que ressources génériques et les packages existants faisant référence à des plans de travail se chargeront avec des ressources bitmap générant des avertissements `Linked file not found`.

## Importation de plans de travail

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

L’extraction du plan de travail peut être déclenchée par :
* Dépôt du fichier `.ai` dans un package ou un dossier de l&#39;Explorateur
* Dépôt du fichier `.ai` dans un graphe de Substance
* Utilisation de l&#39;action **Lier > fichier Illustrator** dans le menu contextuel d&#39;un package ou d&#39;un dossier dans l&#39;Explorateur

La boîte de dialogue **Sélectionner des images** s’ouvre, vous permettant de sélectionner les plans de travail à extraire dans les ressources bitmap.

>[!INFO]
> 
> L’extraction des plans de travail est effectuée par un outil dédié appelé `aiserver`. Il est appelé lors du chargement d&#39;un fichier `.ai` pour la première fois dans une session et sera répertorié dans les processus en cours d&#39;exécution sur le système.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-import-dialog.png" alt="Extraction de plans de travail dans la boîte de dialogue Sélectionner des images">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Ressource Plan de travail vers bitmap

Les ressources bitmap seront créées dans un dossier nommé d&#39;après le fichier `.ai` avec une icône dédiée, et seront nommées d&#39;après les plans de travail dans le fichier Illustrator.

Chaque ressource bitmap est une [pixellisation](../../learning-tutorials/essentials/glossary/glossary.md#r) du plan de travail correspondant, à la résolution de ce plan de travail. C’est-à-dire que les vecteurs sont rendus en pixels.

Lorsque vous utilisez la ressource dans un graphe de Substance de données en tant que [nœud Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), vous pouvez utiliser le paramètre **Mode de redimensionnement** du nœud pour contrôler la façon dont le plan de travail est mappé à une texture dans une résolution de puissance deux.

Le nœud Bitmap est automatiquement créé à la plus petite résolution de puissance de deux qui peut correspondre au plan de travail, et son paramètre **Mode de redimensionnement** est défini sur `Stretch` par défaut.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-explorer.png" alt="Extraction de plans de travail dans la boîte de dialogue Sélectionner des images">

</td>
</tr>
</table>

>[!NOTE]
> 
> Si le fichier Illustrator utilise des *polices* qui ne sont pas installées sur votre système, les plans de travail seront pixellisés avec les glyphes manquants.\
> Dans ce cas, vous devrez peut-être installer les polices ou convertir le texte en contours dans Illustrator avant l’importation.

### Indexer comme identifiant

La ressource bitmap pointe vers le plan de travail dans le fichier `.ai` par son index.\
Cela signifie deux choses :
* Renommer le plan de travail dans le fichier Illustrator ne modifie pas le nom de la ressource bitmap dans Designer.
* La réorganisation ou la suppression de plans de travail dans le fichier `.ai` entraînera le pointage des ressources bitmap vers des plans de travail différents, ce qui peut créer de la confusion, car les noms des ressources bitmap ne changeront pas.

Consultez la section [Actualisation automatique](#auto-refresh) ci-dessous pour en savoir plus sur la façon dont Designer gère les modifications apportées au fichier `.ai`.

## Actualisation automatique

Lorsque le fichier source `.ai` est modifié et enregistré dans Illustrator, ses plans de travail sont automatiquement réextraits et les ressources bitmap correspondantes sont automatiquement mises à jour.

Toutefois, les modifications apportées à la quantité ou aux noms des plans de travail ne sont pas prises en compte. Plus précisément :
* Les noms des ressources bitmap sont définis lors de l’importation initiale et ne sont pas mis à jour lorsque les noms des plans de travail changent.
* Les plans de travail supprimés entraînent un avertissement `Linked file not found` sur les ressources bitmap correspondantes. La ressource peut toujours être supprimée manuellement.
* Les plans de travail ajoutés ne sont pas importés automatiquement. Vous pouvez réimporter le fichier `.ai` pour extraire les nouveaux plans de travail dans des ressources bitmap.

## Fichiers Illustrator dans la bibliothèque

Les fichiers Illustrator peuvent être répertoriés dans la bibliothèque Designer lorsqu&#39;ils sont présents dans un emplacement [ajouté à la bibliothèque](../../interface/preferences-window/project-settings/project-settings.md#library) et qu&#39;un filtre Bibliothèque est [configuré pour les rendre détectables](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

Les plans de travail du fichier Illustrator sont également répertoriés si le paramètre **Afficher les calques dans les documents Photoshop** est situé au-dessus de la liste des emplacements ajoutés dans les paramètres du projet.
