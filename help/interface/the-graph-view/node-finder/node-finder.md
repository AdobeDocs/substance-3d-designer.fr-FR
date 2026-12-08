---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/interface/the-graph-view/node-finder.html"
breadcrumb-title: ""
description: Utilisez le Finder de nœuds pour rechercher et localiser rapidement des nœuds dans vos graphes de Substance de données afin d’assurer une navigation efficace.
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Node finder
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Node Finder
user-guide-description: ""
user-guide-title: ""
source-git-commit: e211d53716b280fb2d5681d7802047294efff6a8
workflow-type: tm+mt
source-wordcount: '1286'
ht-degree: 0%
---

# Node Finder

![Barre d&#39;outils du Finder de nœuds](node-finder.resources/node-finder-toolbar.png "Barre d&#39;outils du Finder de nœuds")

L&#39;outil Node Finder vous permet d&#39;effectuer une **recherche de nœuds et de variables** à l&#39;aide d&#39;une requête texte.\
Tous les nœuds qui ne correspondent pas à la requête sont grisés pour que les résultats ressortent.

La requête peut correspondre à n&#39;importe lequel de ces critères :

* Un **identifiant d&#39;un graphe** référencé par un instancier
* **identifiant d&#39;un paramètre exposé ou d&#39;une variable** utilisé dans une fonction de paramètre de nœud
* **UID** d&#39;un nœud (identifiant unique)
* Étiquette **d&#39;un nœud**

La recherche peut parcourir [instances de graphe](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) de manière récursive afin que les nœuds et les variables soient disponibles sur [sous-graphes](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md).\
Si vous n&#39;êtes pas sûr du terme exact que vous devez rechercher, une option de recherche floue est disponible pour appliquer une tolérance à la requête.

## Interface

Dans la Vue du graphe, le Finder de nœuds se trouve à l’extrême droite de la barre d’outils principale.\
Appuyez sur **Ctrl+F** (Windows) / **Cmd+F** (macOS) pour activer le champ de requête de la barre d&#39;outils du Finder de nœuds et commencer la recherche.

**Les recherches traversent des graphes**. En d’autres termes, une recherche reste active lors de l’ouverture de graphes à l’aide des actions suivantes :

* Instancier : ouvrir la référence en contexte (Ctrl+E / Cmd+E) (*Remarque :* la modification de graphe en contexte doit être activée dans Modifier > Préférences > Graphe)
* Processeur de pixels : fonction Modifier (Ctrl+E / Cmd+E)
* Processeur de valeurs : fonction Modifier (Ctrl+E / Cmd+E)
* FX-Map : Modifier le graphe FX-Map (Ctrl+E / Cmd+E)
* Paramètres de nœud : fonction Modifier

![Node finder : parcours des graphes pendant la recherche](node-finder.resources/node-finder-traversal.gif "Node finder : parcours des graphes pendant la recherche"){zoomable="yes" align="center"}

### Requête

![Champ de requête Node Finder](node-finder.resources/node-finder-query-field.png "Champ de requête Node Finder")

Les termes de recherche peuvent être saisis dans ce champ et le bouton fléché ouvre une liste de suggestions de requête qui inclut certaines des variables disponibles dans le contexte actuel.

Pour en savoir plus sur les requêtes que vous pouvez effectuer, consultez la section [Requête de recherche](#search-query) ci-dessous.

### Type de nœud

![Type de nœud](node-finder.resources/node-finder-node-types.png "Type de nœud") Ce bouton vous permet de filtrer les résultats de recherche pour ne conserver qu&#39;un type de nœuds spécifique.

Notez que tous les instanciers sont du *même type* de nœud (en fait, le type « instance »), tandis que les noeuds atomiques sont de leur propre type.

+++ types de graphe

La liste est contextuelle par rapport au type de graphe actif.

<table>
<tr style="border: 0;">
<td width="40%" style="border: 0;" align="center">

![Types de nœuds (composition)](node-finder.resources/node-finder-types-compositing.png "Types de nœuds (composition)"){align="center"}

*Types de nœuds pour la composition de graphes*

</td>
<td width="40%" style="border: 0;" align="center">

![Types de nœuds (fonction)](node-finder.resources/node-finder-types-function.png "Types de nœuds (fonction)"){align="center"}

*Types de nœuds pour les graphes de fonction*

</td>
<td width="20%" style="border: 0;" align="center">
</td>
</tr>
</table>

+++

+++ Recherche par type de nœud

![Finder de nœuds : recherche par type de « niveaux » (composition)](node-finder.resources/node-finder-compositing-levels.png "Finder de nœuds : recherche par type de « niveaux » (composition)"){zoomable="yes"}\
*Recherche du type de nœud « Levels » dans un graphe de Substance*

![Finder de nœuds : recherche par type « Swizzle float 3 » (fonction)](node-finder.resources/node-finder-functions-swizzle.png "Finder de nœuds : recherche par type « Swizzle float 3 » (fonction)"){zoomable="yes"}\
*Recherche du type de nœud &#39;Swizzle float 3&#39; dans un graphe de fonction de Substance*

+++

### Options de recherche

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Le bouton <b>Options de recherche ![](node-finder.resources/node-finder-search-options.png)</b> ouvre une liste des paramètres utilisés pour la recherche qui peuvent être activés et désactivés.

Pour en savoir plus sur ces options, consultez la section Options de recherche ci-dessous.

</td>
<td width="30%" style="border: 0;" valign="top">

![Options de recherche Node Finder](node-finder.resources/node-finder-search-options-open.png "Options de recherche Node Finder"){zoomable="yes"}

</td>
</tr>
</table>

## Requête de recherche

Pour rechercher des nœuds, une requête de texte est mise en correspondance avec les propriétés de nœud répertoriées ci-dessous.

>[!NOTE]
>
> Votre requête doit être saisie en tenant compte des avertissements suivants :
> 
> * La recherche ne respecte pas la casse. Par exemple, « Mon libellé de nœud » et « Mon libellé de nœud » renvoient les mêmes résultats.
> * Les espaces avant et après la requête sont ignorés.
> * Plusieurs requêtes ne peuvent pas être effectuées en même temps dans le même graphe. Par exemple, « levels blur » ne correspondra pas aux nœuds « Levels » et « Blur ». De même, les opérateurs logiques ne sont pas pris en charge.

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Identifiants du graphe d’instance

[Les Instanciers](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) sont disponibles à l&#39;aide de <b>l&#39;identifiant</b> des graphes auxquels ils font référence.

</td>
<td width="30%" style="border: 0;" valign="top">

![Node finder : recherche par identifiant de graphe](node-finder.resources/node-finder-functions-identifier.png "Node finder : recherche par identifiant de graphe"){zoomable="yes"}\
*Cliquer sur l&#39;image pour l&#39;agrandir*

</td>
</tr>
</table>

+++ Identifiant dans l’Explorateur

Les graphes sont répertoriés par leur identifiant dans l’Explorateur.

![Explorateur : contenu du pack](node-finder.resources/explorer-package-simple.png "Explorateur : contenu du pack"){zoomable="yes"}

+++

+++ Identifiant dans l’info-bulle de l’instancier

L’info-bulle des instanciers inclut l’identifiant de leur graphe référencé.

![identifiant de Graphe dans l&#39;info-bulle de l&#39;instancier](node-finder.resources/node-finder-compositing-identifier.png "identifiant de Graphe dans l&#39;info-bulle de l&#39;instancier"){zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Paramètres exposés et variables

L&#39;identifiant de [paramètres exposés](../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) ou de toute autre variable peut être recherché directement.

</td>
<td width="30%" style="border: 0;" valign="top">

![Node finder : Node variables](node-finder.resources/node-finder-compositing-variable.png "Node finder : Node variables"){zoomable="yes"}\
*Cliquer sur l&#39;image pour l&#39;agrandir*

</td>
</tr>
</table>

+++ Suggestions de requête

Le champ de requête peut être développé pour afficher une liste de suggestions.

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Il s&#39;agit notamment des [variables intégrées](../../../function-graphs/variables/system-variables/system-variables.md) disponibles pour le type de graphe actif, ainsi que les identifiants des paramètres exposés du graphe.

</td>
<td width="30%" style="border: 0;" valign="top">

![Suggestions de requête Node Finder](node-finder.resources/node-finder-available-query-suggestions.png "Suggestions de requête Node Finder"){zoomable="yes" align="center"}\
*Cliquer sur l&#39;image pour l&#39;agrandir*

</td>
</tr>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

L&#39;identifiant des paramètres exposés peut également être copié ou modifié directement dans les [propriétés de graphe de Substance](../../../compositing-graphs/graph-parameters/graph-parameters.md).

</td>
<td width="30%" style="border: 0;" valign="top">

![Outil de recherche de nœuds : paramètres exposés](node-finder.resources/node-finder-compositing-exposed-parameter.png "Outil de recherche de nœuds : paramètres exposés"){zoomable="yes"}\
*Cliquer sur l&#39;image pour l&#39;agrandir*

</td>
</tr>
</table>

+++

+++ Recherche d’une variable à partir d’un avertissement/d’une erreur de console

Lorsqu&#39;un graphe comporte des erreurs ou des avertissements déclenchés par une <b>variable</b> utilisée par un nœud, accédez à <b>Windows > Console</b> pour afficher l&#39;intégralité du message d&#39;erreur/avertissement qui inclura la variable. Vous pouvez ensuite copier et coller cette variable dans le champ de requête Node Finder pour localiser rapidement le nœud à l’origine du problème.

Les variables peuvent également être copiées directement à partir des données XML dans le fichier SBS à l’aide de n’importe quel éditeur de texte.

![Node finder : variable de recherche à partir de l&#39;avertissement/erreur de console](node-finder.resources/node-finder-console-identifier.png "Node finder : variable de recherche à partir de l&#39;avertissement/erreur de console"){zoomable="yes" align="center"}

+++

+++ Obtenir/définir des nœuds

Lors de la recherche d&#39;une variable dans un graphe, y compris les paramètres exposés, la recherche met en surbrillance tous les nœuds où un nœud [Get](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md) ou [Set](../../../function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence/using-the-set-sequence-nodes.md) utilise cette variable dans l&#39;une des fonctions de paramètre du nœud.

![Node Finder : la recherche d&#39;une variable correspond à Obtenir les nœuds qui l&#39;utilisent](node-finder.resources/node-finder-exposed-parameter-01.gif "Node Finder : la recherche d&#39;une variable correspond à Obtenir les nœuds qui l&#39;utilisent"){zoomable="yes" align="center"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### UID de nœud

Chaque nœud d&#39;un graphe a un numéro d&#39;identifiant unique (UID) qui peut être utilisé pour rechercher ce nœud.

</td>
<td width="30%" style="border: 0;" valign="top">

![Node finder : search by UID](node-finder.resources/node-finder-compositing-uid-search.png "Node finder : search by UID"){zoomable="yes"}\
*Cliquer sur l&#39;image pour l&#39;agrandir*

</td>
</tr>
</table>

+++ Copie de l&#39;UID d&#39;un nœud

L&#39;UID d&#39;un nœud peut être copié dans le Presse-papiers à partir de son menu contextuel.

L&#39;action copie l&#39;UID au format suivant : `uid=1234567890`

![Node finder : copie de l&#39;action UID du nœud](node-finder.resources/node-finder-compositing-uid-copy.png "Node finder : copie de l&#39;action UID du nœud"){zoomable="yes"}

+++

+++ Recherche d’un UID de nœud à partir d’un avertissement/erreur de console

Lorsqu&#39;un graphe comporte des erreurs ou des avertissements déclenchés par un nœud, accédez à Windows > Console pour afficher le message d&#39;erreur/d&#39;avertissement complet qui inclut l&#39;<b>UID</b> du nœud. Vous pouvez ensuite copier et coller cet UID dans le champ de requête Node Finder pour localiser rapidement le nœud à l&#39;origine du problème.

Les UID de nœud peuvent également être copiés directement à partir des données XML dans le fichier SBS à l’aide de n’importe quel éditeur de texte.

![Node finder : recherche de l&#39;UID de nœud à partir de la console](node-finder.resources/node-finder-console-uid.png "Node finder : recherche de l&#39;UID de nœud à partir de la console"){zoomable="yes" align="center"}

+++

### Libellé du nœud

Les nœuds peuvent également être trouvés en utilisant leurs libellés.

La recherche de nœuds spécifiques est particulièrement efficace lorsque l’utilisation de leur libellé exact est désactivée.

## Options de recherche

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

Le bouton <b>Options de recherche ![](node-finder.resources/node-finder-search-options.png)</b> vous permet de basculer entre les modes <b>récursif</b> et <b>flou</b> pour la recherche de nœuds.

Les deux peuvent être activés en même temps.

</td>
<td width="33.33%" style="border: 0;" valign="top">

![Options de recherche Node Finder](node-finder.resources/node-finder-search-options-open.png "Options de recherche Node Finder"){zoomable="yes"}

</td>
</tr>
</table>

### Mode récursif

Activez cette option pour que les recherches parcourent les [instances de graphe](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) pour inclure les résultats de [sous-graphes](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md).

Cette option peut être essentielle lors du dépannage des graphes, si vous devez rechercher un nœud par son UID acquis à partir d&#39;un message d&#39;avertissement ou d&#39;erreur dans la Console.

![Recherche de nœud : recherche récursive](node-finder.resources/node-finder-recursion-01.png "Recherche de nœud : recherche récursive"){zoomable="yes" align="center"}

*La requête à droite met en surbrillance l&#39;instancier ci-dessous, car son graphe référencé à gauche a des correspondances pour cette requête*

+++ Exemple 1

![Node finder : exemple de recherche récursive 1](node-finder.resources/node-finder-recursion-01.gif "Node finder : exemple de recherche récursive 1"){zoomable="yes"}

Un instancier fait référence à un graphe où plusieurs nœuds correspondent à la requête.

+++

+++ Exemple 2

![Node finder : exemple de recherche récursive 2](node-finder.resources/node-finder-recursion-02.gif "Node finder : exemple de recherche récursive 2"){zoomable="yes" align="center"}

L&#39;activation de l&#39;option « Recherche récursive » met en surbrillance l&#39;instancier référençant un graphe où un nœud de Processeur de pixels utilise une variable correspondant à la requête.

+++

### Mode flou

Si vous n&#39;êtes pas sûr de l&#39;orthographe exacte d&#39;une requête, cette option active une <b>tolérance</b> dans les résultats.

Notez que l’utilisation de cette option entraînera probablement des correspondances non souhaitées.

![Node finder : mode flou](node-finder.resources/node-finder-functions-fuzzy.png "Node finder : mode flou"){zoomable="yes" align="center"}
