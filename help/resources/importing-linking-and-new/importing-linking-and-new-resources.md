---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/resources/importing-linking-and-new-resources.html"
breadcrumb-title: ""
description: Découvrez comment importer, lier et créer de nouvelles ressources dans Substance 3D Designer pour vos projets matériaux.
helpx_creative_field: ""
helpx_description: Designer > Resources > Importing, linking and new resources
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Import, liaison et nouvelles ressources
user-guide-description: ""
user-guide-title: ""
source-git-commit: 69c74526c4f4c672e998f67d950ec2a63ada08ae
workflow-type: tm+mt
source-wordcount: '643'
ht-degree: 1%
---

# Import, liaison et nouvelles ressources

Designer prend en charge 3 modes d’importation ou de création de ressources à utiliser dans vos projets.

Toutes les méthodes sont accessibles à partir du menu contextuel d’un package ou d’un élément de dossier dans l’Explorateur.

[Les ressources prises en charge](../resources.md#resource-types) peuvent également être déposées dans un package pour déclencher le processus d&#39;importation.
Si la ressource peut être importée, vous serez invité à sélectionner le mode d’importation. Si ce n’est pas le cas, la ressource sera liée.

Les fichiers qui ne sont pas des ressources prises en charge ou qui ne prennent pas en charge l&#39;[extraction](#extracted-resources) sont liés en tant que [ressources génériques](../resources.md#resource-types).


## Nouvelles ressources

La création d’une nouvelle ressource signifie qu’une ressource de votre pack sera créée à partir de zéro.

Il s’agit notamment des bitmaps, des images vectorielles et des ressources Scène 3D. La nouvelle ressource est créée dans votre pack et peut être modifiée dans Designer.

Les bitmaps et images vectorielles créés fonctionnent de la même manière que les ressources importées. Pour les bitmaps, Designer crée un fichier dans un `<package_name>.resources` en regard du package.

Les ressources scène 3D peuvent être créées à partir de vue 3D à l&#39;aide de l&#39;action `Scene > Create 3D resource from current scene`.\
Cette scène n’existe que dans les données du package sous la forme d’une description, qui peut faire référence à des fichiers externes tels que des scènes et des textures 3D.


## Ressources importées

L’importation d’une ressource signifie que le fichier source est copié à côté de votre fichier SBS dans un dossier `<package_name>.resources` (bitmaps) ou sérialisé directement dans les données du package (images vectorielles).
La copie est ensuite utilisée comme ressource dans votre pack.

Un bitmap importé peut être modifié dans Designer à l&#39;aide des [outils de peinture bitmap](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) dans vue 2D. Il en va de même pour le fichier de SVG importé à l&#39;aide des [outils d&#39;édition vectorielle](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md).

Les ressources importées ne sont **plus liées** à leurs fichiers source d&#39;origine : les modifications apportées au fichier source ne sont pas reportées sur la copie importée.

Dans le cas de [Fichiers AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md), le processus est un peu plus compliqué ; les graphes de Substance et les ressources bitmap sont créés à partir du package AxF. Tous ces éléments peuvent toutefois être modifiés dans leur éditeur respectif : Vue du graphe ou Vue 2D.

>[!WARNING]
>
> Pour les nouveaux packs, les ressources importées et nouvelles ne sont pas enregistrées sur le disque tant que vous n’enregistrez pas le pack. En attendant, tout se trouve dans un emplacement temporaire et est perdu lors de la fermeture de Designer.


## Ressources liées

La liaison d’une ressource signifie que Designer référencera le fichier source à son emplacement d’origine sur le disque. Ce fichier source est en **lecture seule**, ce qui est indiqué par une icône de cadenas sur la ressource.

Les ressources liées sont **synchronisées** avec leurs fichiers source : si le fichier source est modifié, Designer recharge et met à jour automatiquement la ressource dans votre pack.

Par conséquent, un bitmap en edited in Photoshop, des images vectorielles en cours de modification dans Illustrator ou une Scène 3D en cours de modification dans une application 3D peuvent être liés à votre package et seront automatiquement mis à jour dans Designer à mesure que le fichier source est enregistré.


## Ressources extraites

Certains fichiers peuvent être importés dans Designer et leur contenu extrait dans des ressources utilisables dans votre pack.

Il s’agit notamment :

* [Fichiers Photoshop (par PSD)](../../resources/psd-resource/psd-resource.md) : ressources bitmap à partir de calques.
* [Fichiers Illustrator (AI)](../../resources/ai-artboard-resource/ai-artboard-resource.md) : ressources bitmap des plans de travail.
* [Fichiers AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md) : graphe(s) de Substances et ressources bitmap à partir des données et textures de matériau.


## Suppression de ressources

Lors de la suppression d&#39;une ressource d&#39;un package, la boîte de dialogue **Confirmer la suppression de l&#39;élément** s&#39;affiche. Si des éléments en cours de suppression sont *référencés par d&#39;autres ressources*, telles que des [instances de graphe](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) et des [ressources bitmap](../../resources/bitmap-resource/bitmap-resource.md) utilisées dans des [graphes de Substance](../../compositing-graphs/substance-compositing-graphs.md), la boîte de dialogue inclut un *avertissement et une liste* de ces éléments.

>[!WARNING]
>
> Designer ne peut pas suivre les références aux ressources d&#39;autres packages *non chargés*.
>
> Nous vous recommandons donc de ne pas oublier la suppression de ressources et de prendre des mesures pour éviter de rompre les dépendances dans d’autres packages.
> Ces actions incluent la *suppression de toutes les utilisations* de ces ressources avant la suppression.

![&#39;Ressource supprimée en cours d&#39;utilisation&#39; avertissement](importing-linking-and-new-resources.resources/confirm-item-removal.png "&#39;Ressource supprimée en cours d&#39;utilisation&#39; avertissement"){width="512px" align="center" zoomable="yes"}
