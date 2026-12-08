---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/resources/bitmap-resource.html"
breadcrumb-title: ""
description: Apprenez à importer, créer et utiliser des images bitmap dans Substance 3D Designer pour créer des matériaux basés sur des textures.
helpx_creative_field: ""
helpx_description: Designer > Resources > Bitmap resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Ressource bitmap
user-guide-description: ""
user-guide-title: ""
source-git-commit: 321f200d947104d22d1df19522750b4cb060bbf0
workflow-type: tm+mt
source-wordcount: '545'
ht-degree: 1%
---

# Ressource bitmap

Une ressource bitmap est une ressource d&#39;un [package](../../learning-tutorials/essentials/glossary/glossary.md#p).

Il peut être utilisé dans les graphes de Substance via le [nœud Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), alimenté en entrée dans les [bakers](../../bakers/bakers.md), directement appliqué en texture dans la [vue 3D](../../interface/3d-view/3d-view.md), ...


## Stockage

Les bitmaps constituent généralement la plus grande ressource gérée par Designer. C’est pourquoi il est bon que vous compreniez comment Designer gère ces fichiers avec ses deux principaux types de fichiers.

### Dans les fichiers Substance 3D (SBS)

Le stockage des bitmaps dans SBS dépend de si vous [les liez ou les importez](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md), assurez-vous de bien connaître le concept au préalable.\
Les bitmaps créés ou importés peuvent être modifiés à l&#39;aide des [outils de peinture bitmap](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

Contrairement aux SVG (Images vectorielles), les bitmaps sont toujours stockés en externe :
* Les bitmaps **liés** sont référencés in situ à leur emplacement actuel sur le disque et Designer conserve une référence à cet emplacement dans les données du package.
* Les bitmaps **créés ou importés** dans de nouveaux packs sont conservés dans un emplacement temporaire jusqu&#39;à ce que le fichier du pack soit enregistré sur le disque. Une fois enregistrées sur le disque, les bitmaps sont stockées dans un dossier `<package_name>.resources` en regard du package.

### Dans les ressources Substance 3D (SBSAR)

Dans les [fichiers SBSAR](../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md), les bitmaps activement impliqués dans le graphe sont *incorporés* dans le fichier. Cela signifie qu’ils ont un impact important sur la taille finale des fichiers SBSAR.

>[!TIP]
>
> Pour en savoir plus sur cet impact, consultez la page [Directives de réduction de la taille des fichiers](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) dans la section [Pratiques recommandées](../../learning-tutorials/essentials/best-practices/best-practices.md).\
> La page propose des recommandations pour réduire la taille des fichiers bitmap incorporés dans les fichiers SBSAR.


## Type de fichier, mode colorimétrique et résolution

Bien que de nombreux types de fichiers image soient pris en charge, choisissez celui qui convient le mieux à votre cas d’utilisation.\
Les critères pertinents sont les suivants :
* **Compression :** sans perte ou avec perte, et effet sur la taille du fichier.
* **Nombre de bits par pixel :** prise en charge des dégradés lisses, de la précision en virgule flottante et des images HDR.
* **Mode colorimétrique :** RGB, RVBA, niveaux de gris.


## Attributs

Les ressources bitmap d’un package possèdent un certain nombre d’attributs que vous pouvez personnaliser.\
La plupart des attributs n’ont pas d’objectif principal et sont destinés aux filtres de bibliothèque, bien qu’une minorité affecte la taille des fichiers.

| Nom | Description |
| :-- | :-- |
| **Identifiant** | Utilisé pour référencer la ressource bitmap dans un package, doit être unique. |
| **Chemin d&#39;accès au fichier** | Chemin d’accès sur le disque de l’image bitmap référencée par la ressource. |
| **Description** | Description affichée dans les info-bulles de l&#39;[Explorateur](../../interface/the-explorer-window/the-explorer-window.md) et de la [Bibliothèque](../../interface/the-library/the-library.md) pour cette ressource. |
| **Catégorie** | Utilisé pour [trier et organiser la ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) dans la [bibliothèque](../../interface/the-library/the-library.md). |
| **Libellé** | Utilisé pour [trier et organiser la ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) dans la [bibliothèque](../../interface/the-library/the-library.md). |
| **Auteur** | Utilisé pour [trier et organiser la ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) dans la [bibliothèque](../../interface/the-library/the-library.md). |
| **URL d&#39;auteur** | Utilisé pour [trier et organiser la ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) dans la [bibliothèque](../../interface/the-library/the-library.md). |
| **Balises** | Utilisé pour [trier et organiser la ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) dans la [bibliothèque](../../interface/the-library/the-library.md). |
| **Données utilisateur** | Données supplémentaires facultatives, non utilisées sur les bitmaps. |
| **Afficher dans la bibliothèque** | Détermine si le bitmap doit être masqué dans [la vue Bibliothèque](../../interface/the-library/the-library.md). |
| **Format bitmap** | Raw ou Jpeg a un grand effet sur la taille des fichiers SBSAR. Consultez nos [directives de réduction de la taille des fichiers](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) pour en savoir plus. |
| **Qualité de compression bitmap** | N’a d’effet qu’avec la compression Jpeg, et détermine l’équilibre qualité/taille de fichier. |


## Ressources bitmap à partir des fichiers Photoshop et Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![psd-filetype-icon.png](bitmap-resource.resources/psd-filetype-icon.png){width="64"}
![ai-filetype-icon.png](bitmap-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Les fichiers Adobe Photoshop (`.psd`) et Adobe Illustrator (`.ai`) peuvent être importés dans Designer. Les calques et plans de travail inclus dans ces fichiers sont extraits et convertis en ressources bitmap.

Pour en savoir plus, consultez les pages dédiées :
* [Importation de fichiers Photoshop](../psd-resource/psd-resource.md)
* [Importation de fichiers Illustrator](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
