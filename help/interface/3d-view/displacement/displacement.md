---
helpx_url: ""
breadcrumb-title: ""
description: Utilisez la fenêtre contextuelle Displacement pour régler rapidement le displacement et la tessellation appliqués aux maillages d’une Scène 3D.
helpx_creative_field: ""
helpx_description: ""
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: vue 3D - Fenêtre contextuelle Displacement
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '501'
ht-degree: 2%
---

# Fenêtre contextuelle displacement

<table style="margin-top: 32px; margin-bottom: 32px">
    <tr style="vertical-align: top; border: 0">
        <td style="border: 0">
            <p>La fenêtre contextuelle Displacement disponible dans la barre d’outils vue 3D offre des commandes directes pour le displacement et la tessellation des maillages.</p>
            <p>Il existe trois paramètres :<ul>
                <li>Échelle de height</li>
                <li>Niveau de height</li>
                <li>Tessellation</li></ul>
        </td>
        <td style="width: 60%; margin-left: 32px; border: 0">
            <img src="./displacement.resources/3d-view-displacement-popup-mograph.gif" alt="Fenêtre contextuelle displacement dans la vue 3D" />
        </td>
    </tr>
</table>

## Échelle de height

Distance maximale de displacement des vertex de maillage le long de leur normale, en unités de scène.<br>
Il s’agit de la distance parcourue pour une valeur de 1,0 dans la map height.

Lorsqu&#39;un graphe de Substance est connecté à un matériau et que ce graphe inclut un [nœud de sortie](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) avec
<code>heightScale</code> , alors le paramètre d&#39;échelle d&#39;Height dans la fenêtre contextuelle est *désactivé* pour ce matériau
car il est actuellement piloté par le graphe.

>[!TIP]
> 
>Utilisez le nœud [Height aux unités universelles normales](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/normal-map/height-normal-world-units/height-to-normal-world-units.md) et faites correspondre son paramètre « profondeur de l&#39;Height » à la valeur « Échelle de l&#39;Height »
>pour assurer un ombrage correct lors de l’utilisation de displacement.

## Niveau de height

Valeur de niveaux de gris dans la map height utilisée comme *point médian* pour l&#39;height du displacement.
C&#39;est-à-dire la valeur de seuil utilisée comme altitude de 0,0.

Les valeurs inférieures à ce seuil entraînent le déplacement des vertex vers l&#39;arrière, tandis que les valeurs supérieures au seuil entraînent le déplacement
vertex déplacés vers l&#39;avant.

## Tessellation

La tessellation consiste à subdiviser des faces de maillage individuelles en ajoutant un vertex sur leurs segments, puis en se connectant
tous les vertex ont un nouveau vertex en leur centre, de sorte qu&#39;une face devienne **6**.

Le paramètre définit le nombre de fois où les faces doivent être subdivisées de manière récursive.

L&#39;*étendue* du paramètre de tessellation varie en fonction du *moteur de rendu* actuellement utilisé : il peut être appliqué
par maillage ou par matériau.

### Par maillage

Lors de l&#39;utilisation du rendu [Pixelliseur](../3d-renderers/3d-renderers.md#rasterizer) ou [Traceur de chemin GPU](../3d-renderers/3d-renderers.md#gpu-path-tracer), chaque objet Maillage de la scène de données a un *séparateur*
valeur de subdivision.

La subdivision est contextuelle : elle est optimisée de sorte que seule une surface présente une *valeur d&#39;height non uniforme* ou
une *map height non plate* sera subdivisée, quelle que soit la valeur du paramètre.

>[!TIP]
>
>La technique de tessellation implique une étape de préparation qui s&#39;exécute indépendamment de toute tessellation qui se produit réellement. (C’Est-À-Dire `Tessellation factor = 1`)
>Pour les maillages à haute densité de poly, cette étape peut être longue et avoir un impact significatif sur les performances lors de l&#39;utilisation du displacement.
>
>Si la tessellation n&#39;est pas nécessaire, vous pouvez la désactiver entièrement en définissant le paramètre **Affiner le niveau** sur `0` dans les propriétés des objets `Mesh` répertoriés dans l&#39;[Explorateur de Scènes](../scene-browser/scene-browser.md#scene-tree).

### Par matériau

Lors de l&#39;utilisation du moteur de rendu [OpenGL](../3d-renderers/3d-renderers.md#opengl), chaque matériau de la scène a une valeur de subdivision *distincte*, qui
est appliqué à *toutes les faces utilisant ce matériau*.

La subdivision n&#39;est pas contextuelle : les surfaces sont subdivisées le nombre de fois spécifié indépendamment de leur courant
Valeur ou texture height.

## Visualisation de la tessellation

Vous pouvez visualiser le résultat de la tessellation en vérifiant la **structure filaire** du maillage.<br>
Les étapes permettant d’afficher la structure filaire de chaque moteur de rendu sont décrites ci-dessous :

### Traceur de pixellisation/GPU

Utilisez la commande <img src="../3d-view.resources/3d-view-scene-toolbar-render-settings.png" width="22" /> **Paramètres de rendu**
 , puis dans le dock Propriétés, accédez à **Paramètres de rendu > Mode diagnostic** et sélectionnez la **Structure filaire
 Option (espace monde)**.

### OpenGL

Utilisez la commande <img src="../3d-view.resources/3d-view-scene-toolbar-wireframe.png" width="22" /> **Structure filaire**
 bouton.
