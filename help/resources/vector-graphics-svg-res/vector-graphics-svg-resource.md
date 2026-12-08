---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/resources/vector-graphics-svg-resource.html"
breadcrumb-title: ""
description: Importez et utilisez des images vectorielles de SVG en tant que ressources dans Substance 3D Designer pour la création procédurale de matériaux.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Ressource d’images vectorielles (SVG)
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '792'
ht-degree: 1%
---

# Ressource d’images vectorielles (SVG)

Substance 3D Designer prend en charge un nombre limité d’images vectorielles de type et de fonctionnalité, via le format du SVG (Images vectorielles extensibles). Les fichiers du SVG peuvent être importés en tant que ressources externes ou créés directement dans Designer.

Lors de l’importation ou de la création, leurs données sont directement sérialisées dans les données du package, de sorte qu’aucun fichier externe n’est nécessaire. Ils peuvent ensuite être modifiés dans la vue 2D à l&#39;aide des [outils d&#39;édition vectorielle](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md).

Les Images vectorielles peuvent être utilisées dans les graphes de Substance via le [nœud SVG](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md) qui les [pixellise](../../learning-tutorials/essentials/glossary/glossary.md#r) en pixels.

>[!TIP]
>
> Les **fichiers Adobe Illustrator** (`.ai`) peuvent être importés dans Designer. Voir [Ressources bitmap à partir des fichiers Illustrator](#bitmap-resources-from-illustrator-files) ci-dessous.


## Attributs

Les ressources de SVG d’un package ont un certain nombre d’attributs que vous pouvez personnaliser. La plupart des attributs n’ont pas d’objectif principal et sont destinés aux filtres de bibliothèque, mais une minorité affecte la qualité du rendu.

| Nom de l’attribut | Objectif |
| :-- | :-- |
| **Identifiant** | Utilisé pour référencer la ressource SVG dans un package, doit être unique. |
| **Chemin d&#39;accès au fichier** | Chemin d&#39;accès sur le disque du fichier SVG référencé par la ressource. |
| **Description** | Description affichée dans les info-bulles de l&#39;[Explorateur](../../interface/the-explorer-window/the-explorer-window.md) et de la [Bibliothèque](../../interface/the-library/the-library.md) pour cette ressource. |
| **Catégorie** | Utilisé pour [trier et organiser la ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) dans la [bibliothèque](../../interface/the-library/the-library.md). |
| **Libellé** | Utilisé pour [trier et organiser la ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) dans la [bibliothèque](../../interface/the-library/the-library.md). |
| **Auteur** | Utilisé pour [trier et organiser la ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) dans la [bibliothèque](../../interface/the-library/the-library.md). |
| **URL d&#39;auteur** | Utilisé pour [trier et organiser la ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) dans la [bibliothèque](../../interface/the-library/the-library.md). |
| **Balises** | Utilisé pour [trier et organiser la ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) dans la [bibliothèque](../../interface/the-library/the-library.md). |
| **Données utilisateur** | Données supplémentaires facultatives, non utilisées sur les images vectorielles. |
| **Afficher dans la bibliothèque** | Détermine si la ressource SVG doit être masquée dans [la vue Bibliothèque](../../interface/the-library/the-library.md). |
| **Qualité des Images vectorielles** | Affecte la qualité de rendu. La plage n&#39;est pas linéaire et la meilleure qualité est atteinte à 0,5. |


## création de mots de SVG

Étant donné que seul un ensemble limité de fonctionnalités est pris en charge dans Designer, vous devez être attentif aux fonctionnalités visuelles utilisées.

En général, ce qui suit est vrai :

* Seules des formes et des tracés simples primitifs peuvent être dessinés correctement.
* Les contours sont pris en charge, mais leur largeur ne dépasse pas 1 pixel. Le style des contours est ignoré
* Les styles de ligne en pointillés vont certainement céder
* Le texte doit être converti en tracés/contour à rendre
* Les fonctionnalités suivantes ne sont pas prises en charge :
  * [Tracés transparents](https://helpx.adobe.com/ie/illustrator/desktop/manage-objects/reshape-transform-objects/create-compound-paths.html)
  * Fonctionnalités avancées telles que les dégradés
  * Eléments de style pour les propriétés CSS


## Options d’exportation recommandées

Les options d’exportation sont légèrement différentes pour chaque application :

<table style="border: 0">
<tr style="border: 0">
<td width="70%" style="border: 0" valign="top">

### Adobe Illustrator

[Adobe Illustrator](https://www.adobe.com/fr/products/illustrator.html) offre un meilleur contrôle sur les exportations de votre SVG si vous tenez compte des options suivantes.

* **Enregistrer sous**, *pas* &#39;Exporter sous&#39; !
* Les **contours** ne sont pas bien pris en charge. Utilisez `Object > Path > Outline Stroke` pour les afficher de manière fiable.
* Le **profil de SVG** n&#39;a pas beaucoup d&#39;importance, bien que le profil `Tiny` utilise (principalement) par défaut des paramètres qui sont définitivement corrects
* **Polices** : convertir en contour
* **Propriétés CSS :** toute option *autre que* &#39;Éléments de style&#39;
* **Conserver Les Fonctionnalités De Modification D&#39;Illustrator** : Décoché
* **Réactif** : décoché

L’image de droite présente les options d’exportation recommandées.

>[!IMPORTANT]
>
> Les plans de travail peuvent affecter le résultat du fichier de SVG généré. Certains modèles de fichiers Illustrator présentent plusieurs plans de travail.\
> Essayez d’en avoir un seul, correctement recadré, et de le faire sélectionner dans la fenêtre du plan de travail lors de l’enregistrement en tant que SVG.

</td>
<td width="30%" style="border: 0" valign="top">

![Options d’exportation Illustrator SVG](vector-graphics-svg-resource.resources/svg-export-options-ai.jpg "Options d’exportation Illustrator SVG"){zoomable="yes" align="center"}
*Cliquer pour agrandir*

</td>
</tr>
</table>

### Inkscape

Inkscape est enregistré en mode natif en tant que SVG, mais avec moins de contrôle sur le format de fichier. Les fichiers Inkscape fonctionnent principalement en mode natif dans l’application, mais avec certaines limitations :

* Les contours ne s’affichent que sur une largeur de 1 px dans Substance 3D Designer. Pour les faire fonctionner, utilisez **Tracé > Contour sur tracé**.
* Le texte ne fonctionnera pas. Utilisez **Chemin > Objet vers chemin** pour que le texte fonctionne.

### Adobe Photoshop

Photoshop a un exporteur de SVG très restreint (`File > Export > Export as..`) qui ne peut actuellement pas produire de résultats corrects pour Substance 3D Designer. Vous pouvez obtenir vos informations de forme et de tracé, mais le style est toujours enregistré en tant qu’éléments, ce qui est incompatible.

Il peut être utilisé pour les masques de forme simples en noir et blanc, où une solution consiste à extraire l&#39;Alpha du SVG à l&#39;aide de la [division d&#39;Alpha](../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md).

Vous pouvez également [importer](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md) un SVG exporté par Photoshop, ce qui vous permet de [modifier les informations de style en mode natif dans l’application.](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)

>[!TIP]
>
> Les fichiers **Photoshop** (`.psd`) peuvent être importés dans Designer et les calques qu&#39;ils contiennent sont extraits et convertis en [ressources bitmap](../bitmap-resource/bitmap-resource.md).\
> Toutes les images vectorielles présentes dans les calques sont pixellisées.
>
> En savoir plus sur la page dédiée : [Importation de fichiers Photoshop](../psd-resource/psd-resource.md).



## Ressources bitmap issues de fichiers Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ai-filetype-icon.png](vector-graphics-svg-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Les fichiers Adobe Illustrator (`.ai`) peuvent être importés dans Designer. Les plans de travail inclus dans ces fichiers sont extraits, pixellisés et convertis en ressources bitmap.

Cette méthode implique la pixellisation des plans de travail avec toutes les fonctionnalités visuelles intactes (dégradés, contours, motifs, effets, ...) au prix de la suppression des informations vectorielles.

En savoir plus sur la page dédiée : [Importation de fichiers Illustrator](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
