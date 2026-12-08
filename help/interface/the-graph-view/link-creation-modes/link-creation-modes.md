---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/interface/the-graph-view/link-creation-modes.html"
breadcrumb-title: ""
description: Découvrez les modes de création de liens dans la vue du graphe de données Substance 3D Designer pour connecter efficacement des nœuds.
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Link creation modes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Modes de création de liens
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4bc8119f74d46907451904f1824a73608cec762c
workflow-type: tm+mt
source-wordcount: '424'
ht-degree: 0%
---

# Modes de création de liens

Dans les graphes de Substance, vous pouvez connecter des nœuds en utilisant l’un des trois modes suivants :

<table style="table-layout:fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Mode de création de lien : standard](link-creation-modes.resources/link-creation-mode-standard.gif "Mode de création de lien : standard"){zoomable="yes"}\
*Cliquer pour agrandir*

</td>
<td style="border: 0;" valign="top">

![Mode de création de lien : matériau](link-creation-modes.resources/link-creation-mode-material.gif "Mode de création de lien : matériau"){zoomable="yes"}\
*Cliquer pour agrandir*

</td>
<td style="border: 0;" valign="top">

![Mode de création de lien : matériau compact](link-creation-modes.resources/link-creation-mode-compact-material.gif "Mode de création de lien : matériau compact"){zoomable="yes"}\
*Cliquer pour agrandir*

</td>
</tr>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-standard.png) **Standard** (1)

Aucune condition n&#39;est imposée.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-material.png) **Matériau** (2)

Les entrées et les sorties sont mises en correspondance en fonction de leur utilisation.

Si un seul des deux a une utilisation, la connexion est effectuée comme en mode Standard.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-compact.png) **matériau compact** (3)

Comme le Matériau.

Les entrées et les sorties appartenant au même *groupe* sont réduites.

</td>
</tr>
</table>

Vous pouvez basculer entre les modes à tout moment dans la barre d&#39;outils graphe en cliquant sur le bouton ![](link-creation-modes.resources/link-creation-mode.png) **Mode de création de lien** ou à l&#39;aide des raccourcis clavier répertoriés ci-dessus.

Dans les modes **Matériau** et **matériau compact**, les connexions entre les entrées et les sorties avec *utilisations non correspondantes* sont interdites.

## Les modes

|                 | ![link-creation-mode-icon-standard.png](link-creation-modes.resources/link-creation-mode-icon-standard.png)<br>Standard | ![link-creation-mode-icon-matériau.png](link-creation-modes.resources/link-creation-mode-icon-material.png)<br>Matériau | ![link-creation-mode-icon-compact.png](link-creation-modes.resources/link-creation-mode-icon-compact.png)<br>matériau compact |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Entrées** | Toutes les entrées sont visibles. | Toutes les entrées sont visibles | Seulement 1 entrée par groupe |
| **Sorties** | Toutes les sorties sont visibles. | Toutes les sorties sont visibles | Une seule sortie par groupe |
| **Liens** | Tous les liens sont visibles. | Tous les liens sont visibles | Un seul lien par groupe (vert) |
| **Connexions** | Vous connectez les liens un par un. | Vous connectez des liens en tant que groupe de matériaux à liens multiples en fonction des utilisations correspondantes.<br>Lorsqu&#39;une utilisation est présente à une extrémité, la connexion est une connexion standard. | Vous connectez des liens en tant que groupe de matériaux à lien unique. |

{style="table-layout:fixed"}

## Affectation de groupes

<table>
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Vous devez affecter des groupes aux nœuds **Entrée** et **Sortie** du graphe afin d&#39;utiliser les modes **Matériau** et **matériau compact**.

Vous attribuez un groupe dans les paramètres **Attributs** du nœud en remplissant le nom du groupe dans la propriété **Groupe**. Un groupe peut correspondre à n&#39;importe quelle valeur de chaîne et les liens seront regroupés s&#39;ils partagent *exactement le même* nom de groupe sensible à la casse.

Les entrées et sorties groupées d&#39;un graphe sont indiquées visuellement en étant *entourées d&#39;une capsule sombre* sur les instances de nœuds référençant ce graphe.

</td>
<td width="25%" style="border: 0;" valign="top">

![capsule de groupe sur le nœud](link-creation-modes.resources/link-creation-mode-group-node.png "capsule de groupe sur le nœud"){zoomable="yes"}

</td>
</tr>
</table>

![Attribut de groupe](link-creation-modes.resources/link-creation-mode-group.png "Attribut de groupe"){zoomable="yes" align="center"}\
*Cliquer pour agrandir*

## Correspondance des liens avec l’utilisation

Une fois les liens regroupés, les entrées individuelles doivent être mises en correspondance avec les sorties. Cela se fait via l&#39;attribut **Utilisation** des nœuds **Entrée** et **Sortie**. Si l&#39;utilisation entre l&#39;entrée et la sortie *correspond*, un lien sera créé. Si aucune utilisation correspondante n’est trouvée, aucun lien n’est établi.

![Attribut d&#39;utilisation](link-creation-modes.resources/link-creation-mode-usage.png "Attribut d&#39;utilisation"){zoomable="yes" align="center"}\
*Cliquer pour agrandir*
