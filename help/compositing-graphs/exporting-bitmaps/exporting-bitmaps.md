---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-designer/substance-compositing-graphs/exporting-bitmaps.html"
breadcrumb-title: ""
description: Découvrez comment exporter des textures et des bitmaps à partir de graphes de composition de Substances pour les utiliser dans des applications et des workflows externes.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exporting Bitmaps
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Exportation d’images bitmap
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 2%
---

# Exportation d’images bitmap

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Cette page explique comment Substance 3D Designer peut exporter vers de nombreux formats de fichiers Bitmap différents et comment exporter plusieurs mosaïques d’UV par lots.Si vous souhaitez [exporter vers des fichiers PSD](../exporting-psd-files/exporting-psd-files.md), une page distincte est dédiée à cette opération.

</td>
<td width="70%" style="border: 0;" valign="top">

![Exportation simplifiée](exporting-bitmaps.resources/exportflow.png "Exportation simplifiée")

</td>
</tr>
</table>


## Exportation de concepts

Il est bon de garder à l’esprit les points suivants lors de l’export d’un bitmap :

* Vous **exportez à partir d&#39;un graphe**, et non d&#39;un pack. Un pack ne génère pas de contenu image par lui-même.
* Le nombre (et la résolution) de bitmaps exportés sont déterminés par les **Sorties** d&#39;un graphe.
* Le type de fichier est défini pour toutes les sorties/bitmaps.
* L&#39;exportation est différente de la [publication](../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md). Assurez-vous de bien comprendre la différence !

## Affichage de la boîte de dialogue « Exporter les sorties »

Une fois que vous êtes prêt à exporter, il existe deux façons d’accéder à la boîte de dialogue Exporter :

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Dans la fenêtre [Explorateur](../../interface/the-explorer-window/the-explorer-window.md), cliquez avec le bouton droit de la souris sur le graphe à exporter et sélectionnez **« Exporter les sorties sous forme d&#39;images bitmap »**

![](exporting-bitmaps.resources/export-explorer.gif){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

Dans la [Vue du graphe](../../interface/the-graph-view/the-graph-view.md), en cliquant sur le bouton Outils ![](exporting-bitmaps.resources/tools-button.png) et en choisissant **« Exporter les sorties... »**

![](exporting-bitmaps.resources/export-graph.gif){zoomable="yes"}

</td>
</tr>
</table>

## Exporter les textures

La boîte de dialogue « Exporter les sorties » s’ouvre par défaut sur l’onglet « Textures », qui vous permet d’exporter la sortie des textures par graphe.
Des options de personnalisation de l’exportation s’affichent.

1. **Destination :** emplacement de tous les fichiers à enregistrer.
2. **Format :** type de fichier utilisé pour tous les fichiers exportés.
3. **Modèle :** méthode générique pour générer des types de fichiers basés sur des mots-clés de métadonnées. Un exemple de nom de fichier basé sur la première sortie est indiqué ci-dessous, à des fins de vérification.\
   Toutes les options disponibles sont répertoriées ci-dessous :
   * `$(graph)` - nom du graphe actuel
   * `$(identifier)` - identifiant de la sortie actuelle
   * `$(description)` - description de la sortie actuelle
   * `$(label)` - libellé de la sortie actuelle
   * `$(user\_data)` - données utilisateur personnalisées de la sortie actuelle
   * `$(group)` - groupe de sortie de la sortie actuelle
   * `$(colorspace)` - espace colorimétrique de la sortie actuelle (disponible uniquement pour les modes *OCIO* et *ACE Adobe* [gestion des couleurs](../../color-management/color-management.md))
4. **Sorties :** Activez ou désactivez des sorties et des groupes de sorties spécifiques à partir de votre graphe. Les boutons activent ou désactivent tous les éléments. Utile lorsqu’une seule image bitmap a été modifiée.
5. **Exportation automatique :** bouton bascule pour activer la réexportation automatique des sorties du graphe dès qu&#39;une modification est apportée. Uniquement pour le graphe actif. Peut être lourd et lent en fonction des paramètres.
6. **Exporter :** exporte avec les paramètres actuels ou ferme la boîte de dialogue.

![Boîte de dialogue Exporter les sorties](exporting-bitmaps.resources/fromgraph-1.png "Boîte de dialogue Exporter les sorties"){align="center"}

>[!INFO]
> 
> Les textures sont exportées à la résolution calculée dans le graphe, qui héritera souvent de la résolution parent du graphe. Accédez à la page [Taille de sortie](../../compositing-graphs/output-size/output-size.md) pour en savoir plus sur le calcul de la résolution d&#39;image dans les graphes de Substance.

## Textures par lot

Lorsque vous travaillez avec des maillages UV-Tile dans Designer, la boîte de dialogue Exporter peut être utilisée d’une manière légèrement différente qui permet l’exportation par lots de plusieurs UV-Tile à la fois. Assurez-vous de bien comprendre ce workflow et d&#39;avoir correctement attribué un [graphe de Substance](../../compositing-graphs/substance-compositing-graphs.md) à une ou plusieurs UV-Tiles.\
L’onglet Lot permet également d’exporter plus rapidement votre graphe à une résolution différente de la résolution de travail (parent).

Démarrez la boîte de dialogue avec les mêmes méthodes que celles décrites ci-dessus, en vous assurant simplement d&#39;avoir *fait un clic droit sur le graphe attribué par UV-Tile dans l&#39;Explorateur*, ou d&#39;avoir *ouvert le graphe attribué par UV-Tile* dans la vue du graphe lors de l&#39;utilisation du bouton Outils.

1. **textures par lots :** assurez-vous de sélectionner cet onglet au lieu de l&#39;onglet **Textures** standard, sinon les options 2 à 3 ne seront pas disponibles.
2. **Tuiles UV :** tout comme pour les sorties, vous pouvez activer ou désactiver l&#39;exportation de Tuiles UV spécifiques.
3. **[Taille de sortie](../../compositing-graphs/output-size/output-size.md) :** remplacez la résolution d&#39;exportation, ce qui vous permet de travailler plus petit et plus efficace, tout en exportant à la taille maximale.

![Boîte de dialogue Sorties d’exportation par lot](exporting-bitmaps.resources/batch.png "Boîte de dialogue Sorties d’exportation par lot"){align="center"}

## MaterialX

Accédez à la [page dédiée](../export-materialx/export-materialx.md) pour en savoir plus sur l&#39;exportation de sorties du graphe vers [MaterialX](../../learning-tutorials/essentials/glossary/glossary.md#m).
