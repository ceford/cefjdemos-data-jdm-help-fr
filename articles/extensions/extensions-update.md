<!--
{
  "source": "https://docs.joomla.org/Help4.x:Extensions:_Update",
  "title": "Extensions : Mettre à jour",
  "description": "", 
  "author": ""
}
-->

## Description

Cette page vous permet de mettre à jour les extensions installées qui fournissent un serveur de mise à jour. La mise à jour en direct de l'extension se fait sans avoir besoin de télécharger et d'installer manuellement les fichiers de l'extension mise à jour. Ils sont obtenus à partir du serveur de mise à jour distant en utilisant des méthodes de connexion HTTP standard.

### Éléments communs

Certains éléments de cette page sont couverts dans des articles d'aide distincts :

* [Barres d'outils](jdocmanual?article=help/common-elements/toolbars).
* [Filtres de liste](jdocmanual?article=help/common-elements/list-filters).
* [En-têtes de colonnes de liste](jdocmanual?article=help/common-elements/list-column-headers).
* [Ordre des éléments de liste](jdocmanual?article=help/common-elements/list-ordering).
* [Pagination de liste](jdocmanual?article=help/common-elements/list-pagination).

## Comment y accéder

- Sélectionnez **Système → Panneau de mise à jour → Extensions** depuis le menu d'administration. Ensuite, pour effectuer une mise à jour...
  - Sélectionnez la case à cocher d'un ou plusieurs éléments à mettre à jour.
  - Sélectionnez le bouton **Mettre à jour** dans la barre d'outils.

## Capture d'écran

![Liste des mises à jour des extensions](../../../fr/images/extensions/extensions-update/01-update-list.png)

## Mises à jour de sécurité

À partir de Joomla 5.4.9 et 6.2, une étiquette sous le nom indique qu'une mise à jour corrige un problème de sécurité, et la gravité de ce problème :

- **Critical** (critique) ou **High** (élevé) : une étiquette rouge. Installez la mise à jour dès que possible.
- **Medium** (moyen) ou **Bas** : une étiquette orange.

L'étiquette indique le problème le plus grave corrigé depuis la version que vous avez installée. Il peut s'agir d'un problème corrigé dans une version antérieure à celle maintenant disponible.

C'est le développeur de l'extension qui fournit cette information. Une mise à jour sans étiquette peut aussi corriger un problème de sécurité.

## Conseils

- Seules les extensions qui supportent le système de mise à jour Joomla! seront listées dans cet écran. Si vous utilisez des extensions qui ne supportent pas le système de mise à jour ou si vous n'êtes pas sûr, consultez le site web du développeur de l'extension.
- Il est important de maintenir vos extensions à jour. Ne pas le faire peut exposer une vulnérabilité dans votre installation Joomla! qui peut être exploitée par des pirates.
- Il est recommandé de sauvegarder les fichiers de votre installation Joomla! ainsi que la base de données avant d'essayer de mettre à jour les extensions ou l'installation de Joomla! elle-même. Cela garantira que vous pouvez restaurer votre installation Joomla! à son état précédent si la mise à jour échoue ou provoque des résultats inattendus.
