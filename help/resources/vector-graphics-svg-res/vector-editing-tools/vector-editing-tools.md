---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/resources/vector-graphics-svg-resource/vector-editing-tools.html"
breadcrumb-title: ""
description: Utilisez les outils d’édition vectorielle pour créer et modifier des graphiques SVG dans Substance 3D Designer afin de bénéficier de textures procédurales.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource > Vector editing tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Outils d’édition vectorielle
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1866'
ht-degree: 1%
---

# Outils d’édition vectorielle

Cette page décrit les outils de modification disponibles dans le panneau [vue 2D](https://docs.substance3d.com/display/SDDOC/2D+view) pour les images vectorielles compatibles.


## Vue d’ensemble

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Le panneau [vue 2D](https://docs.substance3d.com/display/SDDOC/2D+view) propose des outils d&#39;édition vectorielle de base qui vous permettent de créer ou de modifier des images vectorielles *manuellement* directement dans [Substance 3D Designer](https://www.adobe.com/fr/products/substance3d-designer.html). Ces outils sont particulièrement utiles, par exemple, pour créer rapidement des *masques* ou des *motifs*.

Les outils prennent en charge les entrées de stylet. Pour tirer parti des écrans stylet, vous pouvez [désancrer](https://docs.substance3d.com/display/SDDOC/Customizing+your+workspace) le panneau [Vue 2D](https://docs.substance3d.com/display/SDDOC/2D+view), puis le placer et le redimensionner dans une configuration plus confortable pour la peinture.

Les modifications peuvent être *annulées individuellement* et toutes les autres fonctionnalités du panneau vue 2D sont toujours *disponibles* pendant que vous modifiez l&#39;image vectorielle, telles que le panneau [Histogramme](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Histogram), l&#39;[affichage en mosaïque](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Viewport) et l&#39;[image d&#39;arrière-plan](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Backgroundimage).

</td>
<td style="border: 0;" valign="top">

![](vector-editing-tools.resources/2dview-vectorediting-main.png){zoomable="yes"}

</td>
</tr>
</table>

>[!IMPORTANT]
>
> Vous ne pouvez modifier que les [ressources d&#39;image vectorielle](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) [nouvelles ou importées](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources).

>[!TIP]
>
> Les utilisateurs ayant accès à **Adobe Illustrator** peuvent créer des images vectorielles dans Illustrator, puis importer les fichiers Illustrator (`.ai`) dans Designer pour utiliser les plans de travail du fichier directement dans les graphes en tant qu’images bitmap pixellisées.
>
> En savoir plus sur la page dédiée : [Importation de fichiers Illustrator](../../ai-artboard-resource/ai-artboard-resource.md)


## Activation des outils d’édition vectorielle

Les outils d&#39;édition vectorielle seront automatiquement activés dans le panneau [Vue 2D](https://docs.substance3d.com/display/SDDOC/2D+view) lorsque les critères suivants concernant une image d&#39;image vectorielle seront remplis :

* L&#39;image images vectorielles est une ressource [nouvelle ou importée](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources)
* Le bitmap s&#39;affiche dans le panneau [Vue 2D](https://docs.substance3d.com/display/SDDOC/2D+view)

Les images d&#39;images vectorielles *nouvelles* peuvent être créées de l&#39;une des manières suivantes :

* Dans le panneau [Explorateur](https://docs.substance3d.com/display/SDDOC/The+Explorer+Window), cliquez sur RMB sur un *pack SBS* ou sur un *dossier* dans un pack pour afficher son menu contextuel, puis ouvrez le sous-menu **Nouveau** et sélectionnez l&#39;option **SVG**
* Dans un [graphe](https://docs.substance3d.com/display/SDDOC/The+Graph+view), créez un [nœud de SVG](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md) et sélectionnez l&#39;option **À partir d&#39;une nouvelle ressource...** dans le menu contextuel

La fenêtre **Nouvelles données vectorielles** s&#39;ouvre et vous permet de définir le *nom* et la *résolution* de la nouvelle ressource images vectorielles.

>[!TIP]
>
> Pour des performances optimales avec les outils d&#39;édition vectorielle, nous vous recommandons d&#39;utiliser des images d&#39;image vectorielle avec des résolutions *de deux*, par exemple 128, 256, 512, 1024, ...

### Exportation d’images vectorielles à partir d’autres logiciels

Designer *uniquement* prend en charge les images vectorielles utilisant le format de fichier **SVG**.

Pour optimiser la compatibilité et la fiabilité de Designer et de ses outils d&#39;édition, assurez-vous que tous les objets sont convertis en *contours* et dissociés en *objets distincts* à l&#39;aide de *couleurs plates*, de sorte qu&#39;*aucun des éléments suivants ne subsiste* :

* **Texte**
* **Dégradés**
* **Motifs** (à la fois pour les fonds et les contours)
* **Styles**

Les utilisateurs d&#39;**Adobe Illustrator** peuvent se reporter à l&#39;image jointe pour connaître les *paramètres d&#39;exportation recommandés pour le SVG.*

+++ Options d’exportation Adobe Illustrator

![Options d’exportation Illustrator pour SVG](vector-editing-tools.resources/demo-svg.png "Options d’exportation Illustrator pour SVG"){width="80%" align="center" zoomable="true"}

+++

>[!NOTE]
>
> Pour en savoir plus sur les limitations du SVG, l&#39;exportation à partir d&#39;autres logiciels et propriétés du SVG dans Designer, consultez la section [Images vectorielles (SVG)](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md).


## Outils

Les outils et options de peinture sont disposés dans les *barres d&#39;outils* du panneau [Vue 2D](https://docs.substance3d.com/display/SDDOC/2D+view). Ces barres d&#39;outils peuvent être redéfinies l&#39;emplacement sur *n&#39;importe quel côté* du panneau ou sous forme de *barre d&#39;outils flottante*, en cliquant et en maintenant **LMB** sur leur *poignée* (affichée sous la forme d&#39;une triple ligne), puis en relâchant **LMB** à l&#39;emplacement souhaité.

Deux barres d’outils s’affichent lorsque les outils d’édition vectorielle sont activés :

* **Sélection d&#39;outil** **barre d&#39;outils** : vous permet de *sélectionner un outil* ainsi que les *couleurs de remplissage/contour*. Par défaut, cet outil est placé sur le côté *gauche* du panneau vue 2D
* **Barre d&#39;outils des options d&#39;outil** : vous permet de définir les *options* pour l&#39;*outil actuellement sélectionné*. Par défaut, cet outil est placé dans la partie *supérieure* du panneau vue 2D

Les raccourcis clavier vous permettent d’accéder rapidement aux outils et sont indiqués ci-dessous entre parenthèses après le nom de l’outil/de la fonction :

+++ Choix de couleur

![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-primary.png)![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-secondary.png) Les *vignettes* **de Choix de couleur** vous permettent de définir une couleur de *remplissage* et de *contour* pour les formes vectorielles. Vous pouvez ouvrir l&#39;**éditeur de couleurs** pour chacune de ces couleurs de l&#39;une des manières suivantes :

* **Couleur de fond :** cliquez sur la vignette de la couleur de *fond* (en haut) ou double-cliquez sur LMB sur la zone de travail

* **Couleur du contour :** cliquez sur la vignette de couleur du *contour* (en bas) ou *maintenez la touche Ctrl* enfoncée et double-cliquez sur LMB sur la zone de travail

Les couleurs définies seront ensuite appliquées aux *formes actuellement sélectionnées*.

Si la couleur de *contour* actuelle est *noire*, c&#39;est-à-dire la luminance 0 ou RGB (0, 0, 0), elle *ne* sera pas appliquée aux formes sélectionnées tant que vous n&#39;aurez pas *cliqué sur la vignette de couleur de contour*.

+++

+++ Transformation

![Outil Transformation](vector-editing-tools.resources/2dview-vectorediting-transformation.png "Outil Transformation"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-transformation.png) L&#39;outil **Transformation** (V) peut sélectionner des formes, qui sont ensuite incluses dans un gadget de transformation.\
Cet objet vous permet d&#39;effectuer les actions suivantes :

| Action | Description |
| :-- | :-- |
| **Déplacer** | Cliquez et maintenez le LMB *à l&#39;intérieur* de l&#39;objet. |
| **Échelle** | Cliquez et maintenez le bouton de la souris enfoncé sur l&#39;une des *poignées carrées* le long de l&#39;objet pour *mettre à l&#39;échelle* l&#39;objet horizontalement, verticalement ou les deux. Par défaut, la mise à l&#39;échelle est effectuée par rapport à la poignée sur le côté *opposé* de l&#39;objet. Vous pouvez maintenir la touche Alt enfoncée pour effectuer la mise à l&#39;échelle par rapport au *centre* de l&#39;objet, et maintenir la touche Maj enfoncée pour *verrouiller* le *rapport* largeur/height de l&#39;objet. |
| **Rotation** | Cliquez et maintenez le bouton de la souris enfoncé à côté de l&#39;une des *poignées carrées* le long de l&#39;objet, *à l&#39;extérieur* de l&#39;objet. |

+++

+++ Nœud

![Outil Nœud](vector-editing-tools.resources/2dview-vectorediting-node.png "Outil Nœud"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-node.png) L&#39;outil **Nœud** (A) vous permet de sélectionner des vertex individuels (c&#39;est-à-dire des nœuds) de la forme sélectionnée et de modifier sa position et ses poignées, ainsi que d&#39;ajouter et de supprimer des vertex. Une fois qu’une forme est sélectionnée, les actions suivantes peuvent être effectuées :

| Action | Description |
| :-- | :-- |
| **Ajouter un vertex** | Ctrl + LMB sur le contour de la forme |
| **Supprimer le vertex** | Ctrl + LMB en vertex |
| **Déplacer le vertex** | Maintenir le LMB sur le vertex |
| **Déplacer les poignées de vertex** | Maintenir la poignée enfoncée |
| **Déplacer indépendamment la poignée de vertex** | Maintenez Alt + LMB enfoncées sur la poignée. Notez que les poignées seront *dissociées* au-delà de ce point jusqu&#39;à ce qu&#39;elles soient *réinitialisées* |
| **Réinitialiser les poignées** | Cliquez sur Alt + LMB en vertex. Les poignées seront réinitialisées à la *position du vertex* |
| **Déplacer les poignées de vertex de réinitialisation** | Maintenez Alt + LMB enfoncées sur le vertex. Les poignées *liées* apparaîtront |

+++

+++ Forme

![Outil Forme](vector-editing-tools.resources/2dview-vectorediting-main.png "Outil Forme"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icons-shape.png) L&#39;outil **Formes** (M) offre un ensemble de formes primitives utilisant la couleur actuelle de *remplissage*, qui peut être créée et modifiée :

* Rectangle
* Ellipse
* Rectangle arrondi : les angles arrondis ont un rayon verrouillé.
* Polygone : crée un octogone.

Pour dessiner une primitive, maintenez la touche LMB enfoncée n&#39;importe où dans la zone de travail à partir de l&#39;un de ses *coins*. Maintenez Alt+LMB enfoncées pour dessiner la forme à partir de son *centre*.

+++

+++ Stylet

![Outil Stylet](vector-editing-tools.resources/2dview-vectorediting-pen.png "Outil Stylet"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-pen.png) L&#39;outil **Stylet** (P) vous permet de dessiner une nouvelle forme personnalisée, en utilisant la couleur actuelle de *remplissage*. Deux modes sont disponibles : **Chemin** et **&#x200B;**.

**CHEMIN**

La forme est dessinée vertex par . Les commandes suivantes sont disponibles :

| Action | Description |
| :-- | :-- |
| **Ajouter un vertex direct** | Cliquez sur LMB |
| **Ajouter un vertex d&#39;entrée/de sortie de courbe** (tangentes alignées) | Maintenir le bouton enfoncé et le faire glisser |
| **Ajouter un vertex d&#39;entrée/de sortie de courbe** (tangentes non alignées) | Maintenir le bouton LMB enfoncé et faire glisser, puis maintenir Alt+LMB enfoncé |
| **Ajouter un vertex d&#39;entrée/de sortie de courbe** | Identique au vertex d&#39;entrée/de sortie de courbe (tangentes non alignées), mais la ligne de sortie doit être placée *au-dessus du nouveau vertex* |
| **Ajouter un vertex d&#39;entrée/de sortie droit** | Maintenir les touches Alt+LMB enfoncées et faire glisser |
| **Fermer la forme sur le vertex suivant** | Maintenir la touche Ctrl enfoncée |
| **Fermer la forme sur le vertex actuel** | Appuyez sur Entrée ou cliquez sur LMB sur le *premier vertex* de la forme active |

**&#x200B;**

Permet de dessiner des formes directement en faisant glisser le stylet sur la zone de travail tout en maintenant la touche LMB enfoncée.

Les vertex sont *automatiquement placés* le long du contour afin que le tracé obtenu corresponde au contour autant que possible. La forme est *automatiquement fermée* à la fin du trait, reliant le premier vertex au dernier du trait.

+++

+++ Extrusion

![Outil Extrusion](vector-editing-tools.resources/2dview-vectorediting-extrude.png "Outil Extrusion"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude.png) L&#39;outil **Extrusion** (E) *ajoute* une forme de *diamètre défini*, dessinée le long d&#39;un tracé à l&#39;aide du *mode de dessin* sélectionné, et applique le résultat dans la zone de travail en suivant le *mode de fusion* défini dans la barre d&#39;outils Options.

Les modes de dessin suivants sont disponibles :

| Mode de dessin | Description |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-freeformpng.png) **Forme Libre** | Trace la forme *directement en faisant glisser* le stylet sur la zone de travail tout en maintenant la touche LMB enfoncée.<br>La forme est ajoutée ensemble à la fin du trait. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-polygonal.png) **Polygonal** | Trace la forme *face par* en cliquant sur LMB pour ajouter un angle.<br>La forme est ajoutée ensemble lorsque vous appuyez sur la touche Entrée.<br><br>La forme dessinée peut être contrôlée à l&#39;aide des paramètres suivants :<ul><li><b>Taille</b> : contrôle le diamètre de la forme radiale dessinée à l&#39;emplacement du curseur.</li><li><b>Smoothness</b> : contrôle la quantité selon laquelle la forme dessinée doit être *lissée et simplifiée* lorsqu&#39;elle est ajoutée à la fin du trait.</li></ul> |

Une fois le dessin terminé, la forme est ajoutée et fusionnée avec la forme actuellement sélectionnée en utilisant l&#39;un des *modes de fusion* disponibles suivants :

| Mode de fusion | Description |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-nomerge.png) **Aucune fusion** | La forme est dessinée *au-dessus* de la forme sélectionnée en tant qu&#39;*objet distinct*. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-union.png) **Union** | La forme est *ajoutée* à la forme sélectionnée. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-subtract.png) **Soustraction** | La forme est *découpée* de la forme sélectionnée. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-intersection.png) **Intersection** | Seules les parties *superposées* de la nouvelle forme et de la forme sélectionnée restent. |

+++


## Opérations sur les formes

![Opérations de forme](vector-editing-tools.resources/2dview-vectorediting-shape-operations.png "Opérations de forme"){zoomable="yes"}

En plus des outils répertoriés ci-dessus, un certain nombre d&#39;opérations peuvent être effectuées sur les *formes sélectionnées*, à l&#39;aide du menu contextuel disponible lorsque vous cliquez sur RMB. Ces opérations ont presque toutes un raccourci clavier (entre parenthèses ci-dessous) sont organisées dans les catégories suivantes :

+++ Ajout et suppression de formes

| Action | Raccourci | Description |
| :-- | :-- | :-- |
| **Copier la sélection** | Ctrl + C | Copier les formes sélectionnées dans le Presse-papiers |
| **Couper la sélection** | Ctrl + X | Copiez les formes sélectionnées dans le Presse-papiers et *supprimez* les formes |
| **Coller** | Ctrl + V | Créez la forme copiée actuellement dans le Presse-papiers, à l&#39;*emplacement du curseur* |
| **Coller en place** | Ctrl + Maj + V | Créez la forme copiée actuellement dans le Presse-papiers, à l&#39;*emplacement de la forme copiée* |
| **Supprimer la sélection** | Supprimer | Supprimer les formes sélectionnées |

+++

+++ Organisation des formes

Les formes sont organisées dans une *pile*, ce qui définit l&#39;*ordre* des formes dans la zone de travail, c&#39;est-à-dire celle qui est au-dessus de laquelle. Par défaut, de nouvelles formes sont créées *au-dessus* de la zone de travail, et les commandes suivantes vous permettent de modifier cette disposition :

| Action | Raccourci | Description |
| :-- | :-- | :-- |
| **Placer au premier plan** | Accueil | *Élève* les formes sélectionnées au *haut* de la pile de formes |
| **En avant** | Page précédente | *Augmente* les formes sélectionnées de *un niveau* dans la pile de formes |
| **En arrière** | Page suivante | *Abaisse* les formes sélectionnées d&#39;un *niveau* dans la pile de formes |
| **Arrière-plan** | Fin | *Abaisse* les formes sélectionnées au *bas* de la pile des formes |

+++

+++ Image Envoyer vers un nouveau SVG

Vous pouvez utiliser des formes dans l&#39;image active pour créer une *nouvelle [ressource de SVG](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)* dans le [package](../../../before-you-start/overview/overview.md) actif. À cet égard, les mesures suivantes sont disponibles :

| Action | Description |
| :-- | :-- |
| **Copier la sélection dans le nouveau SVG** | Crée une nouvelle ressource de SVG et copie les formes sélectionnées *à leur place* dans cette nouvelle image. |
| **Couper la sélection dans un nouveau SVG** | Crée une nouvelle ressource de SVG, copie les formes sélectionnées *à leur place* dans cette nouvelle image et *les supprime* de l&#39;*image active*. |

+++
