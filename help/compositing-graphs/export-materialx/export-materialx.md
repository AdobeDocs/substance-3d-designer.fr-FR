---
title: Export vers MaterialX
description: Designer > graphes de composition de Substance > Exporter vers MaterialX
source-git-commit: 9df21860b983579a237f73a2de3cf3cec43f02e5
workflow-type: tm+mt
source-wordcount: '1243'
ht-degree: 1%
---

# Export vers MaterialX


<table style="border: 0;">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Designer peut exporter les sorties des graphes de Substance vers des fichiers MaterialX.

MaterialX est une norme permettant de décrire l’apparence d’une surface ou d’un volume dans un format portable et interchangeable, à utiliser par les moteurs de rendu 3D pour l’ombrage.\
L’apparence est définie par un graphe avec une bibliothèque standard de nœuds qui peut être développée.

Il utilise le format [XML](../../learning-tutorials/essentials/glossary/glossary.md#x) et est pris en charge par de nombreuses applications et systèmes de rendu, notamment Autodesk Maya, Pixar RenderMan et NVIDIA Omniverse.

En savoir plus : [Site web officiel](https://materialx.org/)

</td>
<td width="25%" style="border: 0;" valign="top">

Logo ![MaterialX](export-materialx.resources/materialx-logo.png){width="256"}

</td>
</tr>
</table>


## Exportation vers MaterialX

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

L&#39;exportation vers MaterialX se fait à partir de la boîte de dialogue [Exporter les sorties](../exporting-bitmaps/exporting-bitmaps.md#displaying-the-export-outputs-dialog).\
L&#39;onglet `MaterialX` est accessible directement à partir d&#39;une action dédiée dans l&#39;Explorateur.

Les sorties du graphe sélectionnées seront incluses dans le fichier MaterialX exporté, à condition qu&#39;elles répondent à *toutes* ces exigences :

1. La sortie est activée
2. La sortie est reliée à un nœud du graphe
3. La sortie a au moins une utilisation définie qui est incluse dans la définition du matériau cible
4. La sortie fournit une valeur qui est prise en charge par son utilisation dans la définition du matériau cible

Des avertissements sont générés pour les sorties activées qui ne répondent pas à ces exigences. Survolez un avertissement pour en savoir plus sur le problème.

Les exigences 3 et 4 sont expliquées plus en détail dans la section suivante.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-explorer.png" alt="Option d’exportation MaterialX dans l’Explorateur" />

</td>
</tr>
</table>

### Boîte de dialogue Exporter

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

L&#39;onglet `MaterialX` de la boîte de dialogue **Exporter les sorties** vous permet de configurer l&#39;exportation des sorties du graphe sélectionnées vers un fichier MaterialX.

Les options d’exportation sont répertoriées ci-dessous.

La section `Outputs` répertorie les sorties du graphe, imbriquées dans leur groupe.\
Chaque sortie est répertoriée par son identifiant, et toute sortie qui ne répond pas aux exigences répertoriées ci-dessus aura une icône d’avertissement à côté. Survolez l’icône pour en savoir plus sur le problème.

Si aucune sortie n&#39;est cochée ou si aucune sortie ne répond aux exigences, le bouton `Export MaterialX` sera désactivé.

Comme pour les onglets `Textures` et `Batch textures`, les paramètres sont enregistrés dans le fichier SBS hébergeant le graphe. Les options d’exportation sont donc conservées entre les sessions et les systèmes.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-dialog.png" alt="Boîte de dialogue d’exportation MaterialX" />

</td>
</tr>
</table>

| Option | Description |
|:--|:--|
| **Fichier MaterialX** | Chemin du fichier MaterialX à exporter.<br><br>Le champ peut être modifié manuellement et déclenche une erreur si le chemin d&#39;accès n&#39;est pas valide et désactive le bouton `Export MaterialX`.<br>L’extension `.mtlx` est automatiquement ajoutée au nom de fichier. |
| **Dossier Maps** | Nom du dossier dans lequel les mappages de texture seront exportés.<br>Si ce champ est vide, il porte par défaut le nom du fichier MaterialX.<br><br>Ce chemin est *relatif* et prend en charge les opérateurs suivants :<br>`/` pour descendre dans la hiérarchie des dossiers,<br>`../` pour remonter dans la hiérarchie des dossiers,<br>`.` pour spécifier l&#39;emplacement actuel.<br><br>Si l&#39;emplacement spécifié n&#39;existe pas actuellement, il est automatiquement créé.<br>Un chemin non valide génère une erreur et désactive le bouton `Export MaterialX`. |
| **Format** | Format de fichier des mappages de texture exportés. Veillez à sélectionner un format qui respecte la précision requise pour la texture. |
| **Motif** | Motif utilisé pour nommer les mappages de texture exportés.<br><br>Les macros sont disponibles en cliquant sur la flèche du champ.<br><br>La macro `{usages}` définie par défaut ajoute toutes les utilisations de sortie, séparées par un trait de soulignement `_`.<br><br>Le champ **Motif** ci-dessous fournit un aperçu du nom de texture exporté sans extension. Sélectionnez une sortie pour afficher l’aperçu de son nom de fichier. |

## Adhésion à la définition du matériau cible

Afin d&#39;assurer la compatibilité avec le moteur de rendu cible, le fichier MaterialX exporté doit définir des propriétés de matériau qui adhèrent à une définition de matériau spécifiée.

Pour ce faire, vérifiez les éléments suivants pour chaque sortie :

>[!INFO]
>
>Actuellement, Designer *uniquement* prend en charge [OpenPBR](../../learning-tutorials/essentials/glossary/glossary.md#o) en tant que définition de matériau pour l&#39;exportation MaterialX.

### Utilisations

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

[Les nœuds de sortie](../nodes-reference-for-com/atomic-nodes/output/output.md) ont un attribut `Usages` qui définit les propriétés de matériau auxquelles la sortie doit être connectée.

Pour OpenPBR, les identifiants d&#39;utilisation de ces propriétés sont répertoriés [ici](../../interface/3d-view/material-properties/material-properties.md#openpbr).

Par exemple, pour qu&#39;une sortie soit connectée à la propriété anisotropie de rugosité de Specular d&#39;un OpenPBR, elle doit avoir l&#39;utilisation `specularRoughnessAnisotropy`.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-usages.png" alt="Utilisation des sorties dans la boîte de dialogue d’exportation MaterialX" />

</td>
</tr>
</table>

Si une sortie a *plusieurs* utilisations prises en charge, elle sera connectée à toutes les propriétés correspondantes dans le fichier MaterialX exporté, à condition que le type de sa valeur soit compatible. (Voir ci-dessous)\
Si une sortie a *aucune* utilisations prises en charge, elle sera entièrement absente du fichier MaterialX exporté.

Si plusieurs sorties ont la *même* utilisation, seule la *première* sera connectée à la propriété correspondante dans le fichier MaterialX exporté.\
L&#39;ordre des sorties est défini dans les [propriétés de graphe](../graph-parameters/graph-parameters.md#outputs).

### Types de valeur

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

La valeur d&#39;une sortie est définie par le nœud auquel elle est connectée.

Le type de cette valeur doit être *compatible* avec le type des propriétés de matériau auxquelles la sortie est connectée.\
Pour l&#39;OpenPBR, ces types sont répertoriés [ici](../../interface/3d-view/material-properties/material-properties.md#openpbr).

Pour les images, les valeurs peuvent être mises en correspondance avec les types suivants :
* Couleur : `float3`, `vector3`
* Niveaux de gris : `float`

Pour les valeurs brutes (par exemple à partir d&#39;un nœud [Constant](../nodes-reference-for-com/node-library/values/constant.md)), le type est strictement appliqué tel quel.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-value-type.png" alt="Types de valeur de sortie dans l’exportation MaterialX" />
<i>Les types de valeur de sortie dans l'exportation MaterialX : <code>Color</code> peut être mappé au type de Base color, <code>float</code> correspond au type de métallisme, <code>Color</code> ne peut pas être mappé au type de rugosité de Specular et génère un avertissement.</i>

</td>
</tr>
</table>


## Spécifications techniques

Designer utilise MaterialX **version 1.38**.

Le matériau est défini à l&#39;aide d&#39;un &#39;Matériau&#39; `surfacematerial` avec une &#39;Surface&#39; `surfaceshader` comme entrée.\
Ce shader a un `SurfaceGraph` dédié en entrée, qui contient les sorties exportées.

### Textures et valeurs

Pour chaque sortie du graphe, un `input` est ajouté à `surfaceshader` et saisi en fonction de la propriété de matériau.

Si la sortie du graphe est fournie avec une *texture*, cette entrée est connectée à un nœud `UsdUVTexture` dans un sous-graphe `SurfaceShader_ND_open_pbr_surface_surfaceshader` qui référence cette texture.

+++ Exemple d’entrée de texture

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_color" type="color3" output="base_color_rgb" nodegraph="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
</open_pbr_surface>
<nodegraph name="SurfaceShader_ND_open_pbr_surface_surfaceshader">
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
    <input name="file" type="filename" value="openpbr_coat/baseColor.png" />
    <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
</UsdUVTexture>
<geompropvalue name="base_color_PrimvarReader" type="vector2" nodedef="ND_geompropvalue_vector2">
    <input name="geomprop" type="string" value="st" />
</geompropvalue>
<output name="base_color_rgb" type="color3" output="rgb" nodename="base_color_ImageTexture" />
```

+++

Si la sortie du graphe est fournie avec une *valeur brute*, cette entrée est directement fournie avec une constante.

+++ Exemple d’entrée de valeur

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_metalness" type="float" value="0.65" />
</open_pbr_surface>
```

+++

### Displacement

Si un graphe a une sortie avec l&#39;utilisation `height` et que sa valeur est une *texture*, le &#39;Matériau&#39; `surfacematerial` aura une entrée &#39;Géométrie&#39; `displacementshader` supplémentaire.\
Ce shader a un `DisplacementGraph` dédié en entrée, qui contient les sorties exportées avec l&#39;utilisation `height`.

+++ Exemple de DisplacementGraph

```
  <displacement name="Geometry" type="displacementshader" nodedef="ND_displacement_float">
    <input name="displacement" type="float" output="displacement_out" nodegraph="DisplacementGraph" />
  </displacement>
  <nodegraph name="DisplacementGraph">
    <subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
      <input name="in2" type="float" value="0.5" />
      <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
    </subtract>
    <UsdUVTexture name="geometry_height_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openpbr_coat/height.png" />
      <input name="st" type="vector2" nodename="geometry_height_Place2d" />
    </UsdUVTexture>
    <place2d name="geometry_height_Place2d" type="vector2" nodedef="ND_place2d_vector2">
      <input name="offset" type="vector2" value="0, 0" />
      <input name="pivot" type="vector2" value="0, 0" />
      <input name="rotate" type="float" value="0" />
      <input name="scale" type="vector2" value="1, 1" />
      <input name="texcoord" type="vector2" nodename="geometry_height_PrimvarReader" />
    </place2d>
    <texcoord name="geometry_height_PrimvarReader" type="vector2" nodedef="ND_texcoord_vector2" />
    <output name="displacement_out" type="float" nodename="geometry_height_subtract" />
  </nodegraph>
```

+++

>[!NOTE]
>
>La propriété `Height scale` du matériau, utilisée pour contrôler la force de l&#39;effet de displacement, n&#39;est actuellement pas exportée vers MaterialX, voir [Limitations](#limitations) ci-dessous.

### Gestion des couleurs

Pour assurer la cohérence visuelle entre les systèmes de rendu, les fichiers MaterialX exportés par Designer définissent les espaces colorimétriques des textures et des valeurs.

#### Espace colorimétrique de travail

Elle est définie dans l’en-tête et utilisée pour toutes les entrées qui ne spécifient pas d’espace colorimétrique explicite.

```
<materialx version="1.38" colorspace="lin_rec709_scene">
```

#### Espaces colorimétriques pour les textures et les valeurs

Dans la plupart des cas, les entrées définiront un attribut `colorspace` pour spécifier l&#39;espace colorimétrique de la valeur ou de la texture.\
Cet attribut remplace l’espace colorimétrique de travail défini dans l’en-tête.

Pour les **textures**, il est défini au niveau d&#39;entrée `UsdUVTexture` en regard du chemin d&#39;accès au fichier.

```
# Base color
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
  <input name="file" type="filename" value="openPBRCoat/baseColor.tif" colorspace="srgb_rec709_scene" />
  <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
(...)
# Metalness
<UsdUVTexture name="base_metalness_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openPBRCoat/metalness_metallic.tif" colorspace="raw" />
      <input name="st" type="vector2" nodename="base_metalness_PrimvarReader" />
    </UsdUVTexture>
```

Pour les **valeurs**, elle est définie au niveau d&#39;entrée `surfaceshader` en regard de la valeur constante et pour les *couleurs rendues uniquement*. (C&#39;est-à-dire que l&#39;espace colorimétrique `raw` est omis.)

```
<open_pbr_surface name="Surface" type="surfaceshader">
  <input name="base_color" type="color3" value="0.2, 0.35, 0.6" colorspace="srgb_rec709_scene" />
  <input name="base_metalness" type="float" value="0.65" />
```

#### Espaces colorimétriques et systèmes de gestion des couleurs

Deux espaces colorimétriques principaux sont utilisés pour les textures et les valeurs, selon qu&#39;ils représentent *des données brutes* (par exemple, la normale, la rugosité, le caractère métallique) ou *des couleurs rendues* (par exemple, la base color, la couleur d&#39;émission).\
Alors que `raw` est toujours utilisé pour les données brutes, l&#39;espace colorimétrique des couleurs rendues dépend du système de gestion des couleurs (CMS) utilisé dans Designer.

Résumé des espaces colorimétriques utilisés dans les fichiers MaterialX exportés :

| CMS | Espace colorimétrique de travail | Entrées de données | Entrées de couleur |
|:--|:--|:--|:--|
| **Hérité** | `lin_rec709_scene` | `raw` | `srgb_rec709_scene` |
| **OCIO** | À partir du fichier de configuration | `raw` | À partir du fichier de configuration |


### Restrictions

**Échelle d&#39;Height**

Si un graphe définit une sortie avec l&#39;utilisation `heightScale`, Designer ne peut actuellement pas exporter cette valeur vers l&#39;entrée `scale` de la « Géométrie » `displacementshader`.\
Par conséquent, pour le moment, cette valeur doit être définie manuellement dans le fichier ou dans l&#39;éditeur de graphe MaterialX qui consomme le fichier.
