---
source-git-commit: cf20f309f28927258bf28a9cef3123650eb55c4a
workflow-type: tm+mt
source-wordcount: '795'
ht-degree: 0%
---
# AGENTS.md

Ce fichier est la source partagée des conseils de référentiel pour les agents AI et les assistants de code.

## Documentation Substance 3D Designer

Ce référentiel contient la documentation de Substance 3D Designer, écrite dans Markdown et publiée sur [Adobe Experience League](https://experienceleague.adobe.com/docs/substance3d-designer.html?lang=en). Il n’y a pas d’étape de création d’application. Les petits utilitaires de création Python et leurs tests unitaires sont inclus avec le contenu.

## Structure du référentiel

* `help/` — pages de documentation, inclusions réutilisables et médias.
* `help/guide/TOC.md` — table des matières. Les entrées de page utilisent des liens relatifs à la racine du référentiel (`/help/...`) ; les entrées de regroupement peuvent être des libellés simples avec des ancrages de section. `TOC.md` contient également des métadonnées d&#39;arborescence (`user-guide-title`, `breadcrumb-title`, `nudge`).
* `help/assets/` — ressources partagées, notamment des icônes et des modèles, ainsi que des images héritées. Placez les nouveaux médias spécifiques à la page dans le dossier `.resources` de la page d’utilisation, et non ici ; conservez les actifs partagés et leurs références.
* `help/learning-tutorials/essentials/glossary/glossary.md` : glossaire, organisé par ordre alphabétique avec des ancres d&#39;en-tête de lettre telles que `#a` et `#m`.
* `help/_includes/snippets.md` — extraits de code réutilisables, y compris des exemples de lignes de catalogue référencées avec `{{sample-<slug>}}`.
* `metadata.md` — page de garde au niveau du référentiel (ID de cloud/solution/produit, `git-repo`, etc.) qui est hérité par tous les `TOC.md`. Ne modifiez cette option que pour les modifications de métadonnées à l’échelle du référentiel ; les métadonnées spécifiques à la page appartiennent à la page de garde.
* `redirects.csv`, `linkcheckexclude.json`, `markdownlint_custom.json`, `pipeline.opts` — configuration du pipeline de publication (redirections, exceptions de vérification de lien, remplacements de règles de liaison, options de pipeline).
* `.agents/skills/` — compétences de création locale de référentiel pour les pages Markdown et de référence de nœud Experience League.
* `scripts/generate-sample.py` — Utilitaire Python qui ajoute ou remplace un extrait de code exemple, insère sa référence de catalogue et copie son téléchargement et son illustration dans le dossier ressources du catalogue.
* `tests/test_generate_sample.py` — tests unitaires pour le générateur d&#39;échantillons.
* `fix-image-names.py` — Utilitaire unique qui renomme les images `help/assets` avec des suffixes entre parenthèses (par exemple `foo(1).png` → `foo_1.png`) et réécrit chaque référence Markdown pour qu&#39;elle corresponde. Ne fait partie d’aucun workflow normal ; à exécuter manuellement uniquement lorsque ces noms de fichiers réapparaissent.

## Convention de dossier/table des matières

Suivez la disposition des dossiers de la section existante plutôt que de dériver les chemins d’accès des libellés de la table des matières. Certains répertoires existants utilisent des noms raccourcis ou historiques et certaines pages s’affichent directement dans un dossier de section.

* Les nouvelles pages autonomes utilisent normalement `<page-name>/<page-name>.md`, avec des noms en majuscules et minuscules.
* Les pages de référence de nœud utilisent la convention de dossier par nœud la plus stricte décrite ci-dessous.
* Les médias spécifiques à la page (images, GIFs, vidéos) se trouvent à côté du fichier Markdown dans `<md-file-name>.resources/`.

Lors de l&#39;ajout ou du déplacement d&#39;une page de navigation, mettez à jour `help/guide/TOC.md` et les liens internes affectés ensemble. Les inclusions réutilisables ne sont pas des pages de navigation. Cochez `redirects.csv` lors de la modification du chemin d&#39;accès d&#39;une page publiée existante.

## Pages de référence des nœuds

Les arborescences de la bibliothèque de nœuds (par exemple, `help/compositing-graphs/nodes-reference-for-com/node-library/<category>/<node>/<node>.md`) sont un type de page distinct avec leur propre mise en page cohérente : une table de HTML icône/description, suivie par les tables ancrées `## Inputs` / `## Outputs` / `## Parameters` (`#inputs`/`#outputs`/`#parameters`) et une galerie `## Examples`. Ils utilisent la matière première **minimale** (uniquement `title` + `description`), et non le bloc de page de contenu standard ci-dessous, modelé sur `.../texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md`. Les médias incorporés (icône, exemple d&#39;images/de GIFs) se trouvent dans un dossier frère `<node-name>.resources/` à côté de la page, référencé de manière relative. Utilisez la compétence `generate-node-documentation` (le cas échéant) pour le modèle de création complet.

## Pages liminaires

Conservez la page de garde des pages existantes, sauf si la tâche nécessite une modification des métadonnées. Les pages plus récentes peuvent utiliser uniquement `title` et `description`. De nombreuses pages de contenu standard conservent ce bloc hérité :

```yaml
---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/<section>/<page>.html"
breadcrumb-title: ""
description: <one/two sentence SEO description>
helpx_creative_field: ""
helpx_description: Designer > <Section> > <Page>
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: <Page title>
user-guide-description: ""
user-guide-title: ""
---
```

Assurez-vous que `description` est précis et concis. Il est utilisé pour le référencement/la recherche de fragments de code.

## Règles de création de contenu

* L&#39;anglais est la source de la vérité ; toutes les autres langues en sont translatées.
* Tous les liens vers d&#39;autres pages de documentation doivent être des liens **relatifs** ; tous les liens vers des ressources externes doivent être des liens **absolus**.
* Le contenu est écrit dans un Markdown parfumé GitHub avec des extensions/gotchas personnalisées de l&#39;Experience League, documenté [ici](https://experienceleague.adobe.com/en/docs/contributor/contributor-guide/writing-essentials/markdown). Lisez `.agents/skills/write-experience-league-markdown/SKILL.md` avant de modifier les pages sous `help/`. Lisez également `.agents/skills/generate-node-documentation/SKILL.md` pour les modifications de référence de nœud.
* Chaque modification soumise est soumise à des vérifications automatiques de liaison et à une validation de liaison dans CI (voir ci-dessous) — vérifiez `markdownlint_custom.json` et `linkcheckexclude.json` avant de supposer qu&#39;une règle s&#39;applique ou qu&#39;un lien doit être corrigé.

## Validation / CI

* `.github/workflows/validate-articles.yml` s&#39;exécute sur les RP ciblant `main`, envoie à `main`, répartit manuellement et commente les RP contenant `retest`, appelant le workflow réutilisable partagé `Adobe-Enterprise-Docs/workflows` pour éclairer Markdown et valider les liens. Il n&#39;y a pas de script local équivalent pour publier la validation dans ce référentiel — CI est la source de vérité pour ces vérifications.
* Pour apporter des modifications au générateur d&#39;échantillons, exécutez `python3 -m unittest discover -s tests -p 'test_generate_sample.py'` à partir de la racine du référentiel. Le générateur et ses tests nécessitent PyYAML (`import yaml`) ; il n&#39;y a pas de manifeste de dépendance. Ces tests sont distincts du processus de validation des articles.
* `.github/workflows/mirror.yml` reflète `main` dans le référentiel public sur push. Il s&#39;agit d&#39;une infrastructure, et non d&#39;un élément que les modifications de contenu doivent modifier.
* `markdownlint_custom.json` étend le jeu de règles `markdownlint.json` partagé et désactive plusieurs règles (MD005, MD007, MD018, MD032, MD033, MD034, MD037, MD040) qui entrent en conflit avec les extensions Markdown personnalisées de l&#39;Experience League (par exemple, HTML en ligne, accentuation non standard). Ne « corrigez » pas le contenu pour respecter ces règles désactivées.
* `linkcheckexclude.json` autorise les modèles de liens (actuellement `example.com`/`example-end.com`) que le vérificateur de liens doit ignorer.

## Conventions de travail

* Il s’agit d’une documentation riche en notes de mise à jour : les notes de mise à jour sont disponibles sous `help/release-notes/`, un dossier par version (par exemple `version-16-0`), plus `all-changes` et `old-versions` pages d’agrégation. Suivez le dossier de la version existante comme modèle lors de l’ajout d’une nouvelle version.
* Pour ajouter un exemple avec l&#39;utilitaire, exécutez `python3 scripts/generate-sample.py <sample.yml>`. La liste YAML requiert des champs de chaîne non vides `Title`, `File` (`.sbs` ou `.zip`), `Description`, `Illustration` (`.png`, `.jpg` ou `.jpeg`) et `Minimum version` (`<int>.<int>.<int>`). Les chemins d’accès aux ressources sont résolus par rapport au fichier YAML. L’utilitaire vous demande confirmation avant de remplacer des échantillons ou des ressources existants.
* Gardez les exemples de définitions dans `help/_includes/snippets.md`, les références dans `help/learning-tutorials/all-samples/all-samples.md` et les actifs dans son répertoire `all-samples.resources/` synchronisés. Conserver le marqueur d&#39;insertion `<!-- sample-item -->`.
