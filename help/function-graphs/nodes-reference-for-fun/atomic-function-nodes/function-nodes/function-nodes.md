---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/function-nodes.html"
breadcrumb-title: ""
description: Accédez aux noeuds de fonction dans les graphes de fonction Substance 3D Designer pour appeler et exécuter des graphes de fonction personnalisés.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Function
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Fonction
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '408'
ht-degree: 0%
---

# Nœuds de fonction

Les noeuds de fonction transforment la valeur d’entrée en fonction de la fonction mathématique qu’ils représentent.

Bien que leurs connecteurs d’entrée ne soient généralement pas typés, ils ne prennent pas en charge tous les types valeur.

## Liste des nœuds

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud Pow](function-nodes.resources/Pow_Node.jpg "Icône de nœud Pow")

</td>
<td width="75%" style="border: 0;" valign="top">

**Pow**

Retourne la première entrée élevée à la puissance de la deuxième entrée : `X^Y`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de 2nœud Pow](function-nodes.resources/2Pow_Node.jpg "Icône de 2nœud Pow")

</td>
<td width="75%" style="border: 0;" valign="top">

**2Pow**

Renvoie 2 à la puissance de sa valeur d&#39;entrée : `2^X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud racine carrée](function-nodes.resources/SquareRoot_Node.jpg "Icône de nœud racine carrée")

</td>
<td width="75%" style="border: 0;" valign="top">

**Racine carrée**

Renvoie la racine carrée de sa valeur d&#39;entrée : `√X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud exponentiel](function-nodes.resources/Exponential_Node.jpg "Icône de nœud exponentiel")

</td>
<td width="75%" style="border: 0;" valign="top">

**Exponentiel**

Renvoie la valeur exponentielle de sa valeur d&#39;entrée : `e^X`\
`e` est approximativement égal à 2,7182818.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud de logarithme](function-nodes.resources/Logarithm_Node.jpg "Icône de nœud de logarithme")

</td>
<td width="75%" style="border: 0;" valign="top">

**Logarithme**

Renvoie le logarithme naturel de sa valeur d&#39;entrée : `ln(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

Icône ![Logarithme de base 2 de nœud](function-nodes.resources/LogarithmBase2_Node.jpg "Logarithme de base 2 de nœud")

</td>
<td width="75%" style="border: 0;" valign="top">

**Base logarithmique 2**

Renvoie le logarithme de base 2 de sa valeur d&#39;entrée : `log2(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud absolu](function-nodes.resources/Absolute_Node.jpg "Icône de nœud absolu")

</td>
<td width="75%" style="border: 0;" valign="top">

**Absolu**

Retourne la valeur absolue de son entrée : `abs(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud de cellule](function-nodes.resources/Ceil_Node.jpg "Icône de nœud de cellule")

</td>
<td width="75%" style="border: 0;" valign="top">

**Ceil**

Arrondit sa valeur d’entrée à une valeur supérieure. Elle renvoie la plus petite valeur d&#39;entier non inférieure à X : `ceil(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![icône de nœud d&#39;Arrondi aux inférieurs](function-nodes.resources/Floor_Node.jpg "icône de nœud d&#39;Arrondi aux inférieurs")

</td>
<td width="75%" style="border: 0;" valign="top">

**Arrondi aux inférieurs**

Arrondit sa valeur d’entrée vers le bas. Elle renvoie la plus grande valeur d&#39;entier ne dépassant pas X : `floor(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![icône de nœud d&#39;Interpolation linéaire](function-nodes.resources/LinearInterpolation_Node.jpg "icône de nœud d&#39;Interpolation linéaire")

</td>
<td width="75%" style="border: 0;" valign="top">

**Interpolation linéaire**

Retourne l&#39;interpolation linéaire entre deux valeurs en fonction d&#39;une valeur flottante : `(1 - X) * A + X * B`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud minimale](function-nodes.resources/Minimum_Node.jpg "Icône de nœud minimale")

</td>
<td width="75%" style="border: 0;" valign="top">

**Minimum**

Retourne la plus basse des deux valeurs d&#39;entrée : `min(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud maximale](function-nodes.resources/Maximum_Node.jpg "Icône de nœud maximale")

</td>
<td width="75%" style="border: 0;" valign="top">

**Maximum**

Renvoie la plus élevée des deux valeurs d&#39;entrée : `max(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud cosinus](function-nodes.resources/Cosine_Node.jpg "Icône de nœud cosinus")

</td>
<td width="75%" style="border: 0;" valign="top">

**Cosine**

Renvoie le cosinus de sa valeur d&#39;entrée en radians : `cos(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud sinus](function-nodes.resources/Sine_Node.jpg "Icône de nœud sinus")

</td>
<td width="75%" style="border: 0;" valign="top">

**Sine**

Renvoie le sinus de sa valeur d&#39;entrée en radians : `sin(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud de Tangente](function-nodes.resources/Tangent_Node.jpg "Icône de nœud de Tangente")

</td>
<td width="75%" style="border: 0;" valign="top">

**Tangente**

Renvoie la tangente de sa valeur d&#39;entrée en radians : `tan(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

Icône de nœud ![Arc tangente 2](function-nodes.resources/ArcTangent2_Node.jpg "Arc tangente 2")

</td>
<td width="75%" style="border: 0;" valign="top">

**tangente Arc 2**

Renvoie l’angle entre le vecteur 2D d’entrée et l’horizontale.

C&#39;est l&#39;inverse de la fonction **Cartésien**.\
Il n&#39;est pas nécessaire de changer les composantes X et Y du vecteur d&#39;entrée comme dans la fonction `atan2` habituelle.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud absolu](function-nodes.resources/Absolute_Node.jpg "Icône de nœud absolu")

</td>
<td width="75%" style="border: 0;" valign="top">

**Cartésien**

Convertit les coordonnées polaires en coordonnées cartésiennes.

Il s&#39;agit de l&#39;inverse de la fonction **Arc tangente 2** : `Length * Float2(cos(Angle), sin(Angle))`\
Les coordonnées polaires sont une distance depuis l’origine et un angle en radians depuis l’horizontale.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icône de nœud aléatoire](function-nodes.resources/Random_Node.jpg "Icône de nœud aléatoire")

</td>
<td width="75%" style="border: 0;" valign="top">

**Aléatoire**

Renvoie une valeur aléatoire comprise entre 0 et la valeur d&#39;entrée `X`

</td>
</tr>
</table>
