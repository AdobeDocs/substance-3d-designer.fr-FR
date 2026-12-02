---
hold: true
title: Importation de fichiers Photoshop
description: Designer > Ressources > Importation de fichiers Photoshop
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 0%
---

# Importation de fichiers Photoshop

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="psd-resource.resources/psd-filetype-icon.png" alt="Icône de fichier Adobe Illustrator">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer prend en charge l&#39;extraction du canevas et des calques des fichiers Adobe Photoshop (`.psd`) en [ressources bitmap](../../resources/bitmap-resource/bitmap-resource.md).

Les [calques](https://helpx.adobe.com/fr/photoshop/desktop/create-manage-layers/get-started-layers/layers-overview.html) sont le composant individuel d’une illustration dans un fichier Photoshop. Chaque calque est extrait dans une ressource bitmap distincte.

</td>
</tr>
</table>


## Importation de calques

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

L’extraction de calques peut être déclenchée par :
* Dépôt du fichier `.psd` dans un package ou un dossier de l&#39;Explorateur
* Dépôt du fichier `.psd` dans un graphe de Substance
* Utilisation de l&#39;action **Lien > Bitmap** dans le menu contextuel d&#39;un package ou d&#39;un dossier dans l&#39;Explorateur

La boîte de dialogue **Sélectionner des images** s&#39;ouvre, vous permettant de sélectionner les calques à extraire dans les ressources bitmap.\
L’élément supérieur du fichier Photoshop est la zone de travail, qui est la version aplatie de l’illustration. Les autres éléments sont les calques individuels.

L&#39;option **cadre complet** permet d&#39;extraire les calques dans les limites de la zone de travail complète, au lieu de leur cadre de sélection distinct.\
Cette option est utile pour préserver les positions relatives des calques qui atteignent les limites de la zone de travail.

>[!INFO]
> 
> L&#39;extraction des calques est effectuée par un outil dédié appelé `psdparse`. Il est appelé lors du chargement d&#39;un fichier `.psd` et sera répertorié dans les processus en cours d&#39;exécution sur le système.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-import-dialog.png" alt="Extraction de calques dans la boîte de dialogue Sélectionner des images">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Ressource Calque vers bitmap

Les ressources bitmap seront créées dans un dossier nommé d&#39;après le fichier `.psd` avec une icône dédiée, et seront nommées d&#39;après les calques dans le fichier Photoshop.

Chaque ressource bitmap est une [pixellisation](../../learning-tutorials/essentials/glossary/glossary.md#r) du calque correspondant, à la résolution de ce calque. C’est-à-dire que les vecteurs et le texte sont rendus en pixels.\
Cela s&#39;applique également à la zone de travail aplatie, qui porte le nom du fichier `.psd`.

Lors de l&#39;utilisation des ressources bitmap dans un graphe de Substance de données en tant que [nœuds bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), vous pouvez utiliser le paramètre **mode de redimensionnement** des nœuds pour contrôler la façon dont les calques sont mappés à des textures dans des résolutions de puissance de deux.

Le nœud Bitmap est automatiquement créé avec la plus petite résolution de puissance sur deux qui peut correspondre au calque, et son paramètre **Mode de redimensionnement** est défini sur `Stretch` par défaut.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-explorer.png" alt="Extraction de calques dans la boîte de dialogue Sélectionner des images">

</td>
</tr>
</table>

>[!NOTE]
> 
> Si le fichier Photoshop utilise des *polices* qui ne sont pas installées sur votre système, les calques seront pixellisés avec les glyphes manquants.\
> Dans ce cas, vous devrez peut-être installer les polices ou pixelliser le texte en pixels dans Photoshop avant de procéder à l’importation.

### Fichier de calque comme identifiant

La ressource bitmap pointe vers la version pixellisée du calque par son nom de fichier. E.g. un calque `my_layer` est référencé par la ressource bitmap avec le chemin `<psd_file_path>/my_layer.png`.

Cela signifie que ces ressources fonctionnent de la même manière que les ressources bitmap standard et que la réorganisation des calques dans le fichier `.psd` ne rompt pas le lien avec leurs ressources bitmap correspondantes.

Consultez la section [Actualisation automatique](#auto-refresh) ci-dessous pour en savoir plus sur la façon dont Designer gère les modifications apportées au fichier `.psd`.


## Actualisation automatique

Lorsque le fichier source `.psd` est modifié et enregistré dans Photoshop, ses calques sont automatiquement réextraits et les ressources bitmap correspondantes sont automatiquement mises à jour.

Toutefois, les modifications apportées à la quantité ou au nom des calques ne sont pas prises en compte. Plus précisément :
* Les noms des ressources bitmap sont définis lors de l’importation initiale et ne sont pas mis à jour lorsque les noms des calques changent.
* Les calques supprimés ou renommés génèrent un avertissement `Linked file not found` sur les ressources bitmap correspondantes. La ressource peut toujours être supprimée manuellement.
* Les calques ajoutés ne sont pas importés automatiquement. Vous pouvez réimporter le fichier `.psd` pour extraire les nouveaux calques dans des ressources bitmap.

## Fichiers Photoshop dans la bibliothèque

Les fichiers Photoshop peuvent être répertoriés dans la bibliothèque Designer lorsqu&#39;ils sont présents dans un emplacement [ajouté à la bibliothèque](../../interface/preferences-window/project-settings/project-settings.md#library) et qu&#39;un filtre de bibliothèque est [configuré pour les rendre détectables](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

Les calques du fichier Photoshop sont également répertoriés si le paramètre **Afficher les calques dans les documents Photoshop** est situé au-dessus de la liste des emplacements ajoutés dans les paramètres du projet.
