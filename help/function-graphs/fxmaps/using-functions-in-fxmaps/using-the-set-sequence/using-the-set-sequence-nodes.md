---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence-nodes.html"
breadcrumb-title: ""
description: Apprenez à utiliser les nœuds SetSequence dans FXMaps pour créer des motifs séquentiels et des variations procédurales.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > FXMaps > Using Functions in FXMaps > Using the SetSequence nodes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Utilisation des nœuds SetSequence
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '775'
ht-degree: 0%
---

# Utilisation des nœuds Définir/Séquence

Cette page décrit les nœuds **Set** et **Sequence**, et fournit un exemple de cas d&#39;utilisation dans le contexte de **FX-Maps**.

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## Vue d’ensemble

Lorsque vous travaillez avec des fonctions dans **FX-Maps**, vous vous retrouvez parfois dans des situations où vous souhaitez générer une valeur à partir du [graphe de fonction de Substance](../../../../function-graphs/the-function-graph/the-function-graph.md) d&#39;un paramètre, afin de pouvoir *l&#39;utiliser dans un autre.* Mais par défaut, un graphe de fonction de Substance ne sort que la valeur *one* : celle qui pilote le paramètre associé.

</td>
<td width="40%" style="border: 0;" valign="top">

![Nœuds Set et Sequence](using-the-set-sequence-nodes.resources/image2017-3-17-15-5-5.png "Nœuds Set et Sequence")

</td>
</tr>
</table>

Dans ce cas, vous pouvez utiliser la combinaison des nœuds **Set** et **Sequence**, ce qui vous permettra de contrôler des variables sur une ou plusieurs fonctions.

Ce processus comprend deux étapes :

1. Le nœud **Set** vous permet de créer une nouvelle variable afin de l&#39;appeler ailleurs et de lui attribuer une valeur.
1. Le nœud **Séquence** est utilisé pour exécuter la logique de l&#39;étape 1 dans son intégralité, *avant d&#39;exécuter une autre branche* du graphe, par exemple la logique réellement impliquée dans la sortie de la valeur attendue pour le graphe actif

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## Nœud Définir

Le nœud **Set** vous permet de définir une nouvelle variable et de lui attribuer le type et la valeur connectés à l&#39;*entrée* du nœud.

Le *nom* de la variable est saisi par l&#39;utilisateur dans les propriétés du nœud.

Par défaut, la variable définie par ce nœud est *uniquement* accessible dans la portée du *parent* de ce graphe de fonction de Substance, par exemple le nœud qui héberge le paramètre défini par la fonction.

</td>
<td width="25%" style="border: 0;" valign="top">

![Définir le nœud](using-the-set-sequence-nodes.resources/image2017-3-17-15-12-52.png "Définir le nœud")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Dans cet exemple, le nom de la variable a été défini sur `myVariable` et sa valeur est **1**.

</td>
<td width="40%" style="border: 0;" valign="top">

![Exemple de nœud](using-the-set-sequence-nodes.resources/image2018-8-30-17-45-35.png "Exemple de nœud"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## Nœud de séquence

Le nœud **Séquence** vous donne le contrôle du *flux d&#39;exécution* des graphes de fonction de Substance, en vous assurant que la *première branche est entièrement exécutée avant la deuxième branche*.

La sortie de la *deuxième branche* est ensuite transmise à la sortie du nœud.

</td>
<td width="25%" style="border: 0;" valign="top">

![Nœud de séquence](using-the-set-sequence-nodes.resources/image2017-3-17-15-17-38.png "Nœud de séquence")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Dans cet exemple, le nœud **Séquence** est défini comme sortie du graphe. La sortie de la fonction est donc la valeur **0.5** sortie par le nœud **Flottant**.

Toutefois, avant cela, la variable **myVariable** est définie avec une valeur flottante de **1.0**. Cette variable peut ensuite être utilisée *ailleurs* dans le contexte du nœud.

</td>
<td width="40%" style="border: 0;" valign="top">

![Exemple de nœud de séquence](using-the-set-sequence-nodes.resources/image2018-8-30-17-49-41.png "Exemple de nœud de séquence"){zoomable="yes"}

</td>
</tr>
</table>

Les nœuds de **séquence** peuvent être *chaînés* pour contrôler le flux d&#39;exécution du graphe.

Par exemple, vous pouvez *définir* une variable en premier, *mettre à jour* sa valeur à un moment ultérieur, puis *lire* sa valeur finale, tout en vous assurant que ces actions se produisent *dans un ordre spécifique*.

![Nœud de séquence chaîné](using-the-set-sequence-nodes.resources/image2018-8-30-17-52-27.png "Nœud de séquence chaîné"){width="80%" zoomable="yes" align="center"}

## Visibilité variable

Sachez qu&#39;une variable déclarée n&#39;est *pas* accessible de n&#39;importe où !\
Alors qu&#39;une variable déclarée au niveau parent peut être accessible aux niveaux enfant, le contraire est *faux*.

Ainsi, les variables définies dans le nœud ne sont *pas* accessibles au niveau du graphe, tandis que les variables définies au niveau du graphe *peuvent* être consultées dans les fonctions de paramètres de son nœud.

Par exemple, cette règle est essentielle pour *exposer un paramètre*, car exposer implique en fait les étapes suivantes :

1. Création d’un paramètre d&#39;entrée de graphe
1. Accès au graphe de fonction de Substance du paramètre
1. Définition de sa valeur comme sortie de la fonction

### Exemple

Prenons un petit exemple : imaginez que nous voulons que la valeur <b>Rotation</b> d&#39;un <b>quadrant</b> nœud soit influencée par la valeur **Couleur/Luminosité** : plus la luminosité est vive, plus la rotation est importante.

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Nous allons maintenant faire fonctionner tout le calcul dans le paramètre **Couleur/Luminosité**. Ce paramètre sera calculé *en premier*. Ainsi, toute variable définie dans celui-ci sera disponible pour les autres paramètres de nœud.

</td>
<td width="50%" style="border: 0;" valign="top">

![Propriétés du quadrant](using-the-set-sequence-nodes.resources/image2018-8-30-18-1-6.png "Propriétés du quadrant"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Notre fonction va être simple : la luminosité sera une valeur aléatoire entre **0** et **1**, cette valeur sera stockée dans la variable `myRotation`, puis nous définirons la valeur comme sortie de la fonction.

Cela signifie que la valeur du paramètre **Couleur/Luminosité** sera aléatoire *et* stockée dans la variable `myRotation`.

Notez que la propriété **Position** est déjà définie par une valeur aléatoire et qu&#39;un nœud **Itérer** est utilisé pour obtenir plusieurs motifs placés de manière aléatoire.

</td>
<td width="50%" style="border: 0;" valign="top">

![Fonction Couleur/Luminosité du quadrant](using-the-set-sequence-nodes.resources/image2018-8-30-18-4-46.png "Fonction Couleur/Luminosité du quadrant"){zoomable="yes"}

</td>
</tr>
</table>

![Motifs dispersés](using-the-set-sequence-nodes.resources/image2018-8-30-18-5-30.png "Motifs dispersés"){align="center"}

<table style="border: 0; table-layout: fixed;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Maintenant que la variable `myRotation` existe et a une valeur, accédons au graphe de la fonction de Substance de la propriété **Rotation du motif**.

</td>
<td width="50%" style="border: 0;" valign="top">

![Menu de la fonction de paramètre de la rotation du motif](using-the-set-sequence-nodes.resources/image2018-8-30-18-7-57.png "Menu de la fonction de paramètre de la rotation du motif")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Dans la fonction, nous lisons la valeur du paramètre `myRotation` à l&#39;aide d&#39;un nœud **Get Flottant** - nous savons que la variable contient une valeur flottante - et la définissons comme sortie de la fonction.

La luminosité contrôle désormais également la rotation.

</td>
<td width="25%" style="border: 0;" valign="top">

![Sortie Get float de la rotation de motif](using-the-set-sequence-nodes.resources/image2018-8-30-18-10-58.png "Sortie Get float de la rotation de motif")

</td>
</tr>
</table>


![Motifs pivotés](using-the-set-sequence-nodes.resources/image2018-8-30-18-12-25.png "Motifs pivotés"){align="center"}
