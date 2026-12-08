---
title: Version 16.1
description: Consultez les notes de mise à jour de Substance 3D Designer version 16.1 pour en savoir plus sur les nouvelles fonctionnalités, les améliorations et les correctifs de bogues.
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '1737'
ht-degree: 0%
---

# Version 16.1

Cette version 16.1 offre un tout nouveau design de graphe pour une meilleure lisibilité, une exportation native MaterialX pour utiliser vos matériaux dans n’importe quel pipeline compatible, et l’importation de fichiers Illustrator pour réutiliser votre illustration vectorielle directement dans vos graphes. Elle introduit également de nouvelles options de redimensionnement pour les bitmaps.

*Date de publication : 8 décembre 2026*

<img src="./version-16-1.resources/version-16-1-banner.png" alt="Bannière Substance 3D Designer version 16.1" style="margin-top: 32px; margin-bottom: 32px">


## Nouveau design de graphe

Le graphe est au cœur de chaque workflow Designer, et il vient d’obtenir un nouveau look !

Les nœuds, les connecteurs et les couleurs ont été repensés pour rendre les graphes **plus faciles à lire**, que vous soyez un utilisateur expérimenté naviguant sur de grands graphes ou débutant avec Designer. Construire des matériaux n&#39;a jamais été aussi bon.

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-graph-before-after.png" alt="Conception de graphes dans Designer 16.0 et 16.1" />

### Un look modernisé

* **Les nœuds** présentent désormais des coins arrondis, des bordures plus fines et des titres plus clairs.
* **Les Connecteurs** ont été repensés, notamment les connecteurs réduits, groupés et « ajouter une entrée ».
* **Les états de sélection et de survol** ont été retravaillés afin que vous sachiez toujours avec quoi vous interagissez.
* **Les nœuds désactivés, ancrés et vides** ont un aspect dédié qui peut être identifié d&#39;un seul coup d&#39;œil.
* Une **palette de couleurs actualisée** vous permet de différencier rapidement les types de nœuds, et les couleurs d&#39;état des éléments restent entièrement visibles lors du zoom arrière.

La nouvelle conception s’applique à tous les types de graphes : graphes de Substance, graphes de fonction et graphes FX-Map.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-substance.png" alt="Nouveau design pour les graphes de Substance" /><br><i>graphe de Substance</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-function.png" alt="Nouvelle conception pour les graphes de fonction" /><br><i>graphe de fonction</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-fxmap.png" alt="Nouvelle conception pour FX-Map graphe" /><br><i>graphe FX-Map</i>
        </td>
    </tr>
</table>

### Interactions plus fluides

La recherche a également été remaniée : la [barre de recherche](../../interface/the-graph-view/node-finder/node-finder.md) est désormais **toujours à portée de main** dans le coin supérieur droit du graphe, et une recherche floue renvoie des résultats plus pertinents.
Quelques améliorations de la qualité de vie accélèrent également le montage de graphes au quotidien :

* Les nœuds ajoutés avec des raccourcis sont maintenant créés **à l&#39;emplacement du curseur**.
* Les éléments sont mis en surbrillance au survol et les nœuds survolés sont affichés au-dessus des nœuds qui se chevauchent.
* Le cadrage avec la touche `F` ignore les connexions sélectionnées et se concentre sur les nœuds sélectionnés.
* De nouveaux cadres peuvent être créés avec une **couleur aléatoire**.
* Maintenez la touche `Alt` enfoncée lors du dessin d’une zone de sélection pour exclure les cadres de la sélection.
* L&#39;option **Afficher les noms de connecteur** est désormais disponible dans les graphes FX-Map.


## Exportation MaterialX

[MaterialX](https://materialx.org/) est une norme libre pour représenter le contenu riche en matériau et en développement de l&#39;aspect, largement prise en charge sur les DCC, les moteurs de jeu et les systèmes de rendu, et portable via USD.

Suite à la prise en charge de [OpenPBR introduite dans Designer 16.0](../version-16-0/version-16-0.md#openpbr-support), vous pouvez désormais **exporter vos graphes de Substance en tant que matériaux MaterialX**. Créez votre matériau une fois dans Designer, puis intégrez-le dans n’importe quel pipeline MaterialX en quelques clics.

<img style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-materialx-render.png" alt="Matériaux exportés depuis Designer en tant que MaterialX et rendus dans d’autres applications" />

### Exporter un graphe en tant que MaterialX

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="50%" style="border: 0">
            <p>Cliquez avec le bouton droit de la souris sur un graphe de Substance dans l'Explorateur et sélectionnez <b>Exporter en tant que MaterialX</b>, ou ouvrez le nouvel <a href="../../compositing-graphs/export-materialx/export-materialx.md">onglet MaterialX</a> dans la fenêtre « Exporter les sorties ».</p>
            <p>Designer génère un fichier <code>.mtlx</code> avec toutes les textures du graphe :</p>
            <ul>
                <li>Choisissez un <b>dossier dédié</b> pour les mappages de texture.</li>
                <li>Les sorties sont <b>vérifiées par rapport au modèle de matériau</b> du graphe afin que le matériau exporté soit valide.</li>
                <li><b>Displacement</b> est pris en charge.</li>
            </ul>
        </td>
        <td width="50%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-export-tab.png" alt="Exporter en tant que MaterialX dans le menu contextuel de l’Explorateur" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>Pour faire de la place pour le nouvel onglet, les onglets existants de la fenêtre Exporter les sorties ont été renommés : **De graphe** est maintenant **Textures**, et **Lot** est maintenant **textures par lot**.

<img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-comp.png" alt="Matériaux exportés depuis Designer en tant que MaterialX et rendus dans d’autres applications" />
<i>OpenPBR rendu dans Designer, exporté au format .matx, puis rendu dans Autodesk Maya avec Arnold.</i>


## Importation de fichiers Illustrator

Importez vos illustrations vectorielles directement dans Designer ! Les fichiers Adobe Illustrator (`.ai`) peuvent désormais être [utilisés comme ressources bitmap](../../resources/ai-artboard-resource/ai-artboard-resource.md), tout comme les [documents Photoshop](../../resources/psd-resource/psd-resource.md).

Logos, décalcomanies, étiquettes, motifs... Continuez à concevoir dans Illustrator et réutilisez vos illustrations comme point de départ pour des variations de matériau infinies.

### Liaison de fichiers Illustrator

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p><a href="../../resources/importing-linking-and-new/importing-linking-and-new-resources.md#linked-resources">Lier</a> un fichier <code>.ai</code> via <b>Lier &gt; fichier Illustrator</b> dans l'Explorateur, ou faites-le simplement glisser dans l'Explorateur ou dans le graphe.</p>
            <p>Si le fichier contient plusieurs plans de travail, la boîte de dialogue <b>Sélectionner des images</b> vous permet de choisir ceux dont vous avez besoin. Chaque plan de travail devient une ressource propre, imbriquée sous son fichier <code>.ai</code> dans l’Explorateur, comme le sont désormais les calques de documents Photoshop.</p>
            <p>L'option <b>Afficher les calques dans les documents Photoshop</b> dans la section « Bibliothèque » des <a href="../../interface/preferences-window/project-settings/project-settings.md"> paramètres du projet</a> s'applique désormais également aux plans de travail Illustrator.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-illustrator-explorer.png" alt="Plans de travail Illustrator dans l’Explorateur" />
        </td>
    </tr>
</table>

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-illustrator-select-artboards.png" alt="Boîte de dialogue Sélectionner des images répertoriant les plans de travail d’un fichier Illustrator" />

### Utilisation de plans de travail dans des graphes

Les plans de travail sont pixellisés dans des nœuds Bitmap, qui sont créés avec la **résolution native** du plan de travail et sont rendus à l’aide du **format du nœud**. Associée aux nouvelles [options de redimensionnement bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md#parameters), votre illustration est placée exactement comme vous le souhaitez.

Comme le fichier `.ai` est lié, les modifications enregistrées dans Illustrator sont **rechargées automatiquement** dans Designer, ce qui vous permet de continuer à itérer sur votre illustration sans la réimporter. Il en va de même pour les calques de documents Photoshop.

>[!NOTE]
>
>L’importation de fichiers Illustrator est disponible uniquement sous Windows et macOS.


## Options de redimensionnement de bitmap

Les bitmaps correspondent rarement à la taille de votre graphe. Le nœud [Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) vous donne désormais un contrôle total sur la façon dont un bitmap est intégré dans sa sortie, afin que les logos, décalcomanies et autres images non carrées conservent leurs proportions.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-stretch.png" alt="Nœud bitmap : Étirer le mode de redimensionnement" /><br><i>Étirer</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-keep-aspect-ratio.png" alt="Nœud bitmap : conserver le mode de redimensionnement du rapport L/H" /><br><i>Conserver les proportions</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-no-resize.png" alt="Nœud bitmap : pas de mode de redimensionnement" /><br><i>Aucun redimensionnement</i>
        </td>
    </tr>
</table>
<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>De nouveaux paramètres sont disponibles sur le nœud Bitmap :</p>
            <ul>
                <li>Le <b>mode de redimensionnement</b> contrôle la taille du bitmap dans la sortie : le <i>Étire</i> remplit entièrement la sortie (comportement précédent et valeur par défaut), le <i>rapport L/H</i> met le bitmap à l'échelle tout en conservant ses proportions et le <i>pas de redimensionnement</i> conserve le bitmap à sa taille d'origine.</li>
                <li>L'<b>alignement</b> positionne l'image bitmap au <i>centre</i> ou dans le coin <i>supérieur gauche</i> de la sortie lorsqu'elle ne la remplit pas.</li>
                <li><b>La couleur de remplissage</b> remplit l'espace vide autour de l'image bitmap.</li>
            </ul>
            <p>Le paramètre <b>Méthode de redimensionnement</b> vous permet toujours de choisir entre le filtrage <i>Lisse</i> et <i>Au plus proche</i>, et est désactivé lorsqu'aucun redimensionnement ne se produit.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-fabric.png" alt="Tissus" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>Les nœuds bitmap créés à partir de calques Photoshop et de plans de travail Illustrator utilisent désormais la puissance de deux résolutions qui correspondent à la résolution native du calque ou du plan de travail, comme c’est déjà le cas pour d’autres bitmaps.


## Autres modifications

### Image vectorielle de la modification

Les [outils d’édition vectorielle](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md) des ressources SVG ont été améliorés avec des générateurs de formes et de tracés améliorés, de nouveaux comportements de stylet de construction, des modificateurs de formes et de tracés raffinés et une prise en charge complète du verrouillage du rapport L/H des formes.

### icônes de graphe

Les icônes de graphe sont désormais générées avec nos nouveaux [rendus 3D](../../interface/3d-view/3d-renderers/3d-renderers.md) internes pour des aperçus plus précis. Le survol de l’icône dans les propriétés affiche un aperçu plus grand.


## Notes de mise à jour

### 16.1.0

*(Publié Le 8 Décembre 2026)*

### Ajouté

* [vue 3D] Maintenez la scène sous le curseur de la souris lorsque vous faites un panoramique avec la caméra
* [vue 3D] Chargement des fichiers de scène avec des OpenPBR au lieu d’ASM
* [vue 3D] Renommez « Pathtracer GPU » en « GPU path tracer ».
* [Bitmap] Ajoutez des options de redimensionnement au nœud Bitmap (mode de redimensionnement, alignement, couleur de remplissage)
* [Bitmap] Mise à jour des descriptions des paramètres de nœud Bitmap
* [Moteur] Mise à jour vers la version 9.7.0
* [Export] Exporter les graphes de Substance sous MaterialX
* [Exporter] Masquer la zone de liste déroulante Espace colorimétrique
* [Exporter] Renommez l’onglet « Lot » en « textures par lot »
* [Exporter] Renommez l’onglet « Du graphe » en « Textures »
* [Graphe] Modernisation de l’aspect et des interactions des graphes
* [Graphe] Mettre à jour l’aspect du graphe de Substance
* [Graphe] Mettre à jour l&#39;aspect du graphe de fonction
* [Graphe] Mise à jour de l’aspect du graphe FX-Map
* [Graphe] Ajout de nœuds à l’emplacement du curseur lors de l’utilisation des raccourcis
* [Graphe] Permet d’utiliser une couleur aléatoire (teinte) lors de la création de cadres
* [Graphe] Afficher la couleur de l’état complet de l’élément lors du zoom arrière
* [Graphe] Afficher les nœuds survolés au-dessus des autres
* [Graphe] N’incluez pas les cadres dans les zones de sélection lorsque vous maintenez la touche Alt enfoncée
* [Graphe] Mise en surbrillance des éléments au survol
* [Graphe] Ignorer les connexions sélectionnées lors du cadrage d’objets avec la touche F
* [Graphe] Barre de recherche toujours visible en haut à droite
* [Graphe] Activez l’option « Afficher les noms de connecteur » des informations de graphe pour les graphes FX-Map
* [Importer] Importez des fichiers .ai Illustrator et pixellisez les plans de travail dans les nœuds Bitmap
* [Importer] Utiliser le format de nœud lors du rendu d’un plan de travail Illustrator
* [Importer] Rendre les ressources bitmap de liaison cohérentes dans l’interface utilisateur
* [Importation] Étendez le paramètre « Afficher les calques dans les documents Photoshop » aux plans de travail Illustrator
* [Importer] Améliorez la mise en page des Explorateurs pour les ressources parent/enfant (calques Photoshop, plans de travail Illustrator).
* [Importer] Rechargez automatiquement les ressources du plan de travail Illustrator et du calque Photoshop lorsque le fichier source change
* [Paramètres] Autoriser les boutons côte à côte pour les paramètres enum
* [Player] Prise en charge des ressources Illustrator
* [Propriétés] Ajouter une info-bulle à l’icône de graphe pour un aperçu plus grand
* [Propriétés] Générez des icônes de graphe avec le nouveau moteur de rendu vue 3D
* [Propriétés] Renommez l’attribut d’espace colorimétrique « NormalXYZ » en « DirectX/OpenGL ».
* [Rechercher] Rendre les outils de recherche toujours visibles dans le graphe
* [SVG] Commentaires du curseur pour le widget de transformation
* [SVG] Générateur de tracés amélioré
* [SVG] Générateur de forme amélioré
* [SVG] Prise en charge complète du verrouillage du rapport L/H des formes
* [Tiers] Mise à jour vers Qt 6.8.9
* [USD Export] Utilisez l’origine des textures pour nommer les textures exportées au lieu d’un nom générique

### Correctifs

* [vue 2D] L’option « Conserver le zoom » n’est pas correctement restaurée
* [vue 2D] Crash lors du changement d’UDIM pour un jeu de bitmaps indisponible
* [vue 3D] Les valeurs 0 et 1 du champ Affiner le niveau produisent des résultats identiques
* [vue 3D] Crash lors de la fermeture de Designer
* [vue 3D] Les scènes GLB/GLTF exportées ne fonctionnent pas
* [vue 3D] Les ressources créées à partir de « Créer une ressource 3D à partir de la scène courante » ne sont pas placées dans « &lt;pkg>/Resources »
* Dans un cas spécifique, le Viewport [vue 3D] est dessiné avec une mémoire corrompue lors de l’initialisation
* [Accessibilité] Message d’état non annoncé automatiquement dans la boîte de dialogue Exporter les sorties (Windows uniquement)
* [Accessibilité] Il manque un libellé au bouton de menu à côté de « Motif » dans la boîte de dialogue Exporter les sorties (Windows uniquement)
* [Contenu] Height Extrude : le paramètre « Format normal » a un type d&#39;éditeur incorrect
* [Crash] crash de démarrage lors de l’importation de modules intégrés Python (Windows uniquement)
* [Moteur] Nœud de Fusion : le masque HDR est bloqué sur les moteurs GPU avec la zone de recadrage modifiée
* [Explorateur] L’option « Nouveau &lt;ressource> » permet de créer la ressource dans « Ressources », quel que soit le dossier sélectionné
* [Export] La boîte de dialogue « Exporter les sorties » affiche le message « Échec du chargement » lorsqu’elle est ouverte
* [Graphe] Résultat incorrect sur le nœud Bitmap avec la puissance de deux ressources lorsque la méthode resize est &#39;Nearest&#39;
* [Graphe] L’annulation du changement de nom peut déclencher la boîte de dialogue de chemin de mise à jour sur l’instance de fantôme
* [I/O] Aucune vignette pour les fichiers .webp et .surface dans la boîte de dialogue Sélectionner des images
* [Importation] Les vignettes ne sont pas centrées dans la boîte de dialogue Sélectionner des images (macOS uniquement)
* [Bibliothèque] crash aléatoire lors du calcul des vignettes de graphe
* [PSD] Les fichiers portant l’extension .PSD (en majuscules) ne sont pas importés en tant que fichiers .psd
* [Ressources] La liaison d’un pack en tant que ressource lie également son contenu
* [Search] Correction des problèmes de recherche flous
* [SVG] L’aperçu du dessin de forme et de tracé ignore les couleurs de fond et de contour actuelles
* [UI] La boîte de dialogue « Gestionnaire de plug-ins » n’a pas de barre de titre et ne peut pas être déplacée (macOS uniquement)
* [UI] Les touches de courbes sont bloquées lors de l’édition en contexte
