---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/interface/the-main-toolbar.html"
breadcrumb-title: ""
description: Découvrez la barre d’outils principale de Substance 3D Designer pour accéder aux outils et commandes courants de votre workflow.
helpx_creative_field: ""
helpx_description: Designer > Interface > Main toolbar
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Barre d'outils principale
user-guide-description: ""
user-guide-title: ""
source-git-commit: dc5c3de1463b822490c6c4270642b7f6fcbbafd3
workflow-type: tm+mt
source-wordcount: '876'
ht-degree: 3%
---

# La barre d’outils principale

![interface-main-toolbar.png](the-main-toolbar.resources/interface-main-toolbar.png)

La barre d’outils principale de Designer en haut de la fenêtre principale se compose de deux parties : le menu principal et les boutons d’accès rapide. Toutes les fonctions du bouton d&#39;accès rapide sont également accessibles via les menus **Fichier** et **Modifier**.

>[!NOTE]
>
> Sur *macOS*, le menu principal est déplacé vers la barre de menus macOS.


## Boutons d’accès rapide

| Icône | Action | Description |
|:--|:--|:--|
| ![](the-main-toolbar.resources/newsubstance.png) | **Nouveau graphe de Substance** | Ouvre la fenêtre [Nouveau graphe](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md). |
| ![](the-main-toolbar.resources/open.png) | **Ouvrir** | Ouvrez un package de [Substance (.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md). |
| ![](the-main-toolbar.resources/saveall.png) | **Enregistrer tout** | Enregistre tous les packs répertoriés dans l&#39;[Explorateur](../../interface/the-explorer-window/the-explorer-window.md). |
| ![](the-main-toolbar.resources/undo.png) | **Annuler** | Annulez la dernière opération. |
| ![](the-main-toolbar.resources/redo.png) | **Rétablir** | Rétablir la dernière opération annulée. |

## Fichier

| Action | Description |
|:--|:--|
| **Nouveau** | Ouvre un sous-menu permettant de créer un graphe ou un pack. <ul><li><b>Nouveau graphe de Substance :</b> vous présente la fenêtre <a href="../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md">Nouveau graphe</a> qui vous permet de configurer un nouveau <a href="../../compositing-graphs/substance-compositing-graphs.md">graphe de Substance</a></li><li><b>Nouveau graphe de fonction de Substance :</b> crée un pack avec un <a href="../../function-graphs/function-graphs.md">graphe de fonction</a></li><li><b>Vide :</b> crée un package vide.</li></ul> |
| **Ouvrir** | Ouvrez un package de [Substance (.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md). |
| **Packs récents** | Affiche la liste des packs récemment ouverts. Cliquez sur une entrée pour l’ouvrir. |
| **Ouvrir les packs de la dernière session** | Ouvre tous les packages ouverts lors de la fermeture ou de la fin de la dernière session. |
| **Enregistrer tout** | Enregistre tous les packages ouverts, y compris ceux chargés en arrière-plan. |
| **Fermer tout** | Ferme tous les packages ouverts. |
| **Recharger les ressources** | Force Designer à recharger [toutes les ressources, y compris les bitmaps et les données de SVG](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md). |
| **Quitter** | Fermez Substance 3D Designer. |

## Édition

| Action | Description |
|:--|:--|
| **Annuler** | Annuler la dernière opération. |
| **Rétablir** | Rétablir la dernière opération annulée. |
| **Préférences** | Ouvre les [Préférences](../preferences-window/preferences-window.md). |

## Outils

| Action | Description |
|:--|:--|
| **Annuler le rendu** | Arrête l&#39;opération en cours pour le moteur de Substance. Peut être utilisé pour interrompre des opérations lourdes et indésirables. |
| **Suspendre le moteur** | Suspend le moteur de Substance. Cela peut accélérer la modification de [graphes de Substance](../../compositing-graphs/substance-compositing-graphs.md) complexes. |
| **Changer de moteur** | Ouvre une fenêtre pour sélectionner le moteur de rendu. Les options sont les suivantes :<ul><li><b>moteurs GPU :</b> DirectX (Windows) / OpenGL (macOS, Linux).</li><li><b>moteurs CPU :</b> NEON (Apple Silicon) / SSE (Tous les autres)</li></ul> |
| **Substance Player** | Gérez l’intégration de Designer avec Substance Player : <ul><li><b>Localiser le lecteur :</b> indiquez à Designer où Player est installé.</li><li><b>Télécharger le lecteur :</b> ouvre la page <a href="https://helpx.adobe.com/substance-3d-player/home.html"></a> de la documentation de la Substance Player de données, où vous pouvez télécharger le lecteur.</li></ul> |
| **Gestionnaire de plug-ins** | Ouvre la fenêtre [Gestionnaire de plug-ins](../../scripting/plugin-manager/plugin-manager.md), dans laquelle vous pouvez installer, charger et décharger les [plug-ins Python pour Substance 3D Designer.](../../scripting/scripting.md) |


## Windows

| Action | Description |
|:--|:--|
| **Nouvel Explorateur** | Ouvre un nouveau dock Explorateur. Plusieurs docks Explorateurs peuvent être ouverts. |
| **Nouvelle vue 3D** | Ouvre un nouveau dock vue 3D. Plusieurs docks vue 3D peuvent être ouverts. |
| **Nouvelle vue Bibliothèque** | Ouvre un nouveau dock Bibliothèque. Plusieurs docks de bibliothèque peuvent être ouverts. |
| **Éditeur Python** | Ouvre l&#39;éditeur Python utilisé pour [évaluer et créer des scripts](../../scripting/scripting.md). |
| **Réinitialiser la mise en page** | Réinitialise l’espace de travail à la disposition par défaut. Toutes les fenêtres seront réorganisées et certaines d’entre elles risquent d’être à nouveau masquées. À utiliser en cas de problèmes avec la disposition du programme. |
| **Annuler l&#39;agrandissement de la fenêtre** | Lorsqu&#39;un panneau est *agrandi*, cette option l&#39;agrandit et restaure la disposition telle qu&#39;elle était *avant* l&#39;agrandissement de la fenêtre |
| **Explorateur** | Afficher/Masquer l&#39;[Explorateur](../the-explorer-window/the-explorer-window.md). |
| **Graphe** | Afficher/masquer la ou les [fenêtre(s) de graphe](../../interface/the-graph-view/the-graph-view.md). |
| **Paramètres** | Affichez/masquez les [propriétés](../properties/properties.md). |
| **Console** | Afficher/Masquer la fenêtre de la console. |
| **vue 3D** | Afficher/Masquer la [vue 3D(s)](../../interface/3d-view/3d-view.md). |
| **Gestionnaire de dépendances** | Afficher/Masquer le [Gestionnaire de dépendances](../../interface/dependency-manager/dependency-manager.md). |
| **Vues 2D** | Afficher/Masquer la [vue 2D](../2d-view/2d-view.md). |
| **Bibliothèque** | Afficher/Masquer la [fenêtre de bibliothèque](../../interface/the-library/the-library.md) |
| **Barre d&#39;outils principale** | Afficher/Masquer la barre d’outils principale (boutons d’accès rapide uniquement). |

>[!NOTE]
>
> Pour en savoir plus sur la gestion du panneau Designer, sa personnalisation et ses fonctionnalités d&#39;amélioration du workflow, accédez à la page [Personnalisation de votre espace de travail](../../interface/customizing-your-wor/customizing-your-workspace.md) de cette documentation.

## Aide

| Action | Description |
|:--|:--|
| **Tutorials** | Ouvre le site web [Substance 3D tutorials](https://substance3d.adobe.com/tutorials/) (anciennement Substance Academy). |
| **Notes de mise à jour** | Ouvre une fenêtre avec le journal des modifications de la dernière version. |
| **Configuration technique** | Indique la configuration technique requise pour exécuter l’application. |
| **Documentation** | Ouvre votre navigateur Web par défaut sur [cette documentation](https://www.adobe.com/go/Substance-3D-doc-Designer_fr). |
| **Documentation sur les scripts** | Ouvre votre navigateur web sur les documents API Python locaux. |
| **Forums** | Ouvre votre navigateur web sur notre forum [Communauté d&#39;assistance](https://forum.substance3d.com/) pour entrer en contact avec la communauté et poser des questions. |
| **Signaler un bug** | Ouvrez la fenêtre de rapport de bogues. |
| **Journal d&#39;exportation** | Exporte les fichiers journaux actuels vers un fichier compressé (.zip), à fournir au support technique. |
| **Donner votre avis** | Ouvre votre navigateur web sur la page d&#39;accueil de la [communauté de support](https://www.adobe.com/go/Substance-3D-feedback-Designer_fr) d&#39;Adobe. |
| **Ressources Substance 3D** | Parcourez le [contenu 3D premium](https://substance3d.adobe.com/assets) pour les abonnés (anciennement Substance Source). |
| **Ressources de la communauté Substance 3D** | Vous permet de parcourir [les ressources gratuites de la communauté](https://substance3d.adobe.com/community-assets/) (anciennement Substance share). |
| **Gérer mon compte** \* | Ouvre la page Web de votre compte Adobe. |
| **Se connecter/Se déconnecter** \* | Vous permet de vous connecter à/hors de votre compte Adobe. |
| **Écran d’accueil** | Affiche la boîte de dialogue [Écran d&#39;accueil](../../interface/home-screen/home-screen.md). |
| **Nouveautés** | Affiche un écran qui met en évidence les fonctionnalités ajoutées à la dernière version de Designer |
| **Écran d&#39;accueil** \* | Affiche l&#39;écran a qui guide les nouveaux utilisateurs à travers l&#39;objectif de Designer et sa place dans l&#39;[écosystème Substance 3D](https://helpx.adobe.com/fr/substance-3d.html) |
| **Partenaires** | Vous permet d’accéder aux avis de non-responsabilité et aux avis pour les intégrations tierces de nos partenaires dans Designer. |
| **À propos de Substance 3D Designer** | Affiche des informations sur l’application et ses composants, telles que le numéro de version. |

\* : ces options sont uniquement disponibles dans la version de Designer installée via [Adobe Creative Cloud pour poste de travail](https://creativecloud.adobe.com/en/apps/download/creative-cloud), qui nécessite un [abonnement Substance 3D](https://www.adobe.com/fr/creativecloud/plans.html?amp%3Bplan=individual#filter=3dar).
