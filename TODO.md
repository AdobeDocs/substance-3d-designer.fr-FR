---
source-git-commit: 47c41fe42fd87d402ccf62160887ac33a1d6395f
workflow-type: tm+mt
source-wordcount: '585'
ht-degree: 0%
---
# TODO


## Général

### Outils

* [ ] modèles pour pages de répertoire + script pour mettre à jour les pages en fonction de la hiérarchie actuelle
* [ ] Mettre à jour les pages de nœuds existantes vers un modèle fourni

### Ajouts

* [ Légende du Graphe ]
* [ ] Liens du tutoriel (tout en boucle, ...)
* [ Raccourcis ] : ajout de raccourcis du pavé tactile pour macOS
* [ ] points d’entrée pour la documentation API Python sur AdobeDocs
* [ ] exemples dans la page contextuelle « Documentation »
* [ ] Problèmes techniques > L’application ne démarre pas : installez manuellement VC Redist sous Windows
* [ Glossaire ] :
  * [ ] HDR
  * [ ] Métallique/Métallique
  * [ ] HDR
  * [ specular ]
  * [ map height ]
  * [ Opacité ]
  * [ ] Frustum
  * [ Espace de Tangente ]
  * [ ] valeur de départ/valeur de départ aléatoire
  * [ ] FX-Map
  * [ processeur de pixels ]
  * [ Paramètre prédéfini ]
  * [ Pixellisation ]
* [ ] Mettez à jour le fichier AGENTS.md et les compétences à gérer :
  * [ ] images : centrage, zoom
  * [ ] tableaux : mise en page automatique/fixe, alignement du texte
* [ ] DESIGNER-12465 : le paramètre `Refine level` est inerte lorsque la Map height est absente ou plate
* [ ] DESIGNER-12652 : guide de dépannage des performances pour le rendu OpenGL destiné aux utilisateurs
* [ ] DESIGNER-11866 : fonctions de mappage tonal
* [ ] DESIGNER-10655 : ajout d&#39;exemples et de références à des exemples de projets pour Processeur de pixels et FX-Maps

### Modifications

* [ ] Restructurer [Utilisation des splines](help/learning-tutorials/workflows/working-with-path-and-splines/working-with-path-and-spline-tools.md) pour définir la priorité des splines
* [ ] Mettez à jour la page `values-in-compositing-graphs` pour tenir compte des nouveaux nœuds à valeur constante (et supprimez la mention du contour jaune)
* [X] Mettez à jour les visuels des connecteurs de nœud dans [héritage-in-substance-compositing-graphes.md](/help/compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)
* [ ] Indiquez si vous souhaitez répéter le gif d&#39;épingle de navigation sur les pages [navigation-épingle.md](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.md) et [the-graphe-view.md](help/interface/the-graph-view/the-graph-view.md) ou l&#39;afficher sur l&#39;une d&#39;entre elles uniquement.
  * [ ] Une fois cette opération effectuée, supprimez l&#39;[ancien gif](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.resources/graph-pin_jumping.gif) de la page d&#39;Épingle.
* [ ] Mettez à jour la page [3d-scène-resource.md](help\resources\3d-scene-resource\3d-scene-resource.md) (anciens gif, scènes appelées maillages, informations obsolètes sur l&#39;état UDIM de la scène)
* [ ] Mettez à jour la page [working-with-sdf-features.md](help\learning-tutorials\workflows\working-with-sdf-functions.md) dans la section &#39;The &#39;P&#39; input&#39;, où le GIF a été modifié et la description doit être mise à jour en conséquence
* [ ] Dans les pages de référence des nœuds, actualisez les visuels du panneau (pas les nœuds). Ils ne sont pas mécaniquement obsolètes, mais semblent très obsolètes (en particulier les dégradés et les niveaux, par exemple)

### Correctifs

* [ ] Correction de la taille des icônes dans [overview.md](help/getting-started/overview/overview.md)
* [ ] Corriger une image rompue dans la page `BnW spots 2`
* [ ] Corriger le lien pour le 1er exemple d&#39;image dans les pages de nœuds (par ex. nouveaux bruits)
* [X] Vérifiez si une colonne vide est censée se trouver à la fin de [manage-parameters.md](help/compositing-graphs/manage-parameters/manage-parameters.md)

### Enquête

* [ ] composant Avant/Après


## Version 16.1

### refonte du graphe

* graphes de composition [X]
  * [X] Noeuds atomiques
  * [ ] pages associées
* [ ] graphes de fonction :
  * [ ] Noeuds atomiques
  * [ ] Couleurs de catégorie
* [ ] FX-Maps
* Visuels de Vue du graphe [X]
* [X] éléments de Graphe
* Finder de nœuds [X]

### Concentrateur d&#39;apprentissage (branche `learning`)

- [X] Comprendre ce qui bloque le téléchargement des fichiers SBS (interrogé [ici](https://adobe-3di.slack.com/archives/CMF1JGMLY/p1790005804708379))
- [X] Découvrez comment tester en direct des pages sans être visibles pour le public ni inclus dans les conditions d’utilisation :
  - Page : ajouter `hold: true` à la page de garde
  - Table des matières : ajouter la balise `{hide-from-toc}` aux éléments de la table des matières
- [X] Explorer les options de filtrage pour la liste des échantillons : Microsite ? ([Exemple](https://experienceleague.adobe.com/en/tools/campaign-error-codes))
  - Évaluation de la disponibilité d’une bibliothèque intégrée à l’application
- [ ] Exemple d&#39;élément de création automatique
  - [ ] Assimiler les métadonnées à partir d&#39;un fichier (JSON, YAML, ...) —> Utiliser les informations SBS (utiliser les attributs de graphe + métadonnées le cas échéant)
  - [ ] Remplir la version min à partir de la version SBS
    - [ ] Configuration et interrogation de la référence pour la version SBS par version Designer
  - Vignette intégrée [X] (cliquer pour agrandir)
  - Marqueur [X] `Beginner-friendly`
- [ ] fournir des exemples d&#39;auteurs avec l&#39;outil de validation SBS
- [X] mentionnent les fichiers SBS téléchargeables à partir de ressources 3D (avec abonnement actif)

#### Ajouts

* Page de destination [X]

Microsite pour le glossaire ?

### Importer `.ai` fichiers

* Page de ressource [X] Ajouter `.ai`
* Page de ressource [X] Ajouter `.psd`
* Page de mise à jour `bitmap-resource` [X]
* Page de mise à jour `vector-graphics` [X]
* Page de mise à jour `resources` [X]

### Exportation MaterialX

* Page [X] Ajouter `export-materialx`
* Page de mise à jour `exporting-bitmaps` [X]
* Page de mise à jour `glossary` [X]
* [X] Détailler la gestion des espaces colorimétriques

### Autres

* Page de noeud atomique [X] Mettre à jour `bitmap` pour inclure de nouveaux paramètres
* Mise à jour [X] de la page `frame` avec un nouveau modificateur pour ignorer les cadres dans la sélection
* [X] Ajouter des liens vers du nouveau contenu dans la page `version-16-1`
* [X] Nouvelle option dans les préférences pour la couleur aléatoire du cadre
* [ ] Mettez à jour les visuels de page `vector-editing-tools` avec de nouvelles visualisations d&#39;interaction
* [X] Renommer « Pathtracer GPU » en « Suivi de chemin GPU »
