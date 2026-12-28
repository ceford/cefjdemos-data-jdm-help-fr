<!--
{
  "source": "https://guide.joomla.org/help-pages-references/workflows/workflow-editor",
  "title": "Éditeur de flux de travail",
  "description": "",
  "author": ""
}
-->

## Description

L'éditeur de flux de travail affiche un flux de travail sous forme de diagramme. Les étapes sont des cases et les transitions sont les lignes qui les relient. Vous pouvez ajouter, modifier, déplacer et supprimer des étapes et des transitions dans le diagramme, plutôt que dans les listes séparées.

### Tutoriels

* [Flux de Publication](jdocmanual?article=user/workflows/workflow).
* [Scénarios de Workflow](jdocmanual?article=user/workflows/workflow-scenarios).

### Pages d'aide associées

* [Flux de travail](jdocmanual?article=help/workflows/workflows).
* [Étapes](jdocmanual?article=help/workflows/stages-basic-workflow).
* [Transitions](jdocmanual?article=help/workflows/transitions-basic-workflow).

## Comment Accéder

- Activez les flux de travail dans **Contenu → Articles → Options → Onglet Intégration** depuis le menu Administrateur. Ensuite...
- Sélectionnez **Contenu → Flux de Travail** dans le menu Administrateur.
- Sélectionnez le bouton dans la colonne **Graphique** du flux de travail.

## Capture d'écran

![éditeur de flux de travail avec trois étapes et trois transitions](../../../fr/images/workflows/workflow-editor/01-workflow-editor.png)

## Le diagramme

Au-dessus du diagramme, vous voyez le nom du flux de travail, s'il est activé, ainsi que le nombre d'étapes et de transitions.

- **Étape** Une case avec le nom de l'étape et son statut : Activé ou Désactivé. L'étape des nouveaux éléments porte la mention Défaut.
- **Transition** Une ligne avec une flèche de l'étape actuelle vers l'étape cible. Le nom de la transition figure sur la ligne. Une transition désactivée est représentée par une ligne en pointillés.
- **De n'importe lequel** Cette case violette n'est pas une étape. Les lignes qui en partent sont des transitions utilisables à chaque étape.

## Ajouter une étape

1. Sélectionnez **Ajouter une étape**.
2. Remplissez le formulaire et sélectionnez **Enregistrer & Fermer**.
3. Faites glisser la nouvelle étape au bon endroit.

## Ajouter une transition

Vous pouvez le faire de deux façons :

- Pointez sur une étape activée. Des points verts apparaissent sur son bord. Faites glisser depuis un point vers une autre étape activée. Le formulaire s'ouvre avec les deux étapes déjà renseignées.
- Sélectionnez **Ajouter une transition** et choisissez **Étape actuelle** et **Étape cible** dans le formulaire. Choisissez **Tous** comme étape actuelle pour une transition depuis n'importe quelle étape.

Remplissez le reste du formulaire et sélectionnez **Enregistrer & Fermer**. Dans le formulaire, vous définissez aussi ce que fait la transition et qui peut l'utiliser.

## Modifier ou supprimer une étape ou une transition

Pointez sur l'étape ou sur le nom de la transition et sélectionnez le bouton avec les trois points. Choisissez ensuite de modifier ou de supprimer.

![menu d'une étape avec les options Modifier l'étape et Supprimer l'étape](../../../fr/images/workflows/workflow-editor/02-workflow-editor-menu.png)

- L'étape par défaut ne peut pas être supprimée. Définissez d'abord une autre étape par défaut.
- Une étape avec des transitions ne peut pas être supprimée. Supprimez d'abord ses transitions.
- Les étapes et transitions supprimées vont dans la corbeille et n'apparaissent plus dans le diagramme. Pour les restaurer ou les supprimer définitivement, ouvrez la liste des étapes ou des transitions, sélectionnez **Filtres d'affichage** et choisissez le statut **Dans la corbeille**.

## Organiser le diagramme

- **Déplacer une étape** Faites glisser l'étape. La nouvelle position est enregistrée automatiquement après quelques secondes. Attendez le message **Tous les changements ont été enregistrés.** en haut à droite avant de fermer l'éditeur.
- **Déplacer la vue** Faites glisser l'arrière-plan, ou faites glisser dans le petit aperçu en bas à gauche.
- **Zoom** Utilisez les boutons plus et moins en bas à droite. Le bouton situé en dessous, **Ajuster la vue**, affiche le diagramme entier.
- **Aperçu** Sélectionnez le bouton de l'aperçu pour le masquer ou l'afficher.

Les positions changent seulement l'apparence du diagramme, pas le fonctionnement du flux de travail.

## Voir le diagramme dans un article

Les auteurs et les éditeurs peuvent aussi voir le diagramme, sans pouvoir modifier le flux de travail. Ouvrez un article dans l'administration ou sur le site, et sélectionnez **Vue graphique** à côté de **Étape du flux de travail**. Le diagramme montre où l'article peut aller ensuite.

## Barre d'outils

- **Fermer** Retourne à la liste des flux de travail.
- **Aide** Ouvre cette page d'aide.
- **Raccourcis** Affiche les raccourcis clavier.

## Raccourcis clavier

| Touche | Action |
| --- | --- |
| Alt + N | Ajouter une étape |
| Alt + M | Ajouter une transition |
| Tab | Aller au groupe suivant : boutons, étapes, transitions |
| Touches fléchées | Aller à l'élément suivant ou précédent du groupe |
| Entrée ou Espace | Sélectionner l'étape ou la transition et ouvrir son menu |
| E | Modifier l'étape ou la transition sélectionnée |
| Suppr ou Retour arrière | Supprimer l'étape ou la transition sélectionnée |
| Maj + touches fléchées | Déplacer l'étape sélectionnée. Si rien n'est sélectionné : déplacer la vue |
| Échap | Annuler la sélection |
| `+` ou `=` | Zoom avant |
| `-` ou `_` | Zoom arrière |
| F | Afficher le diagramme entier |

## Conseils

- Ce que vous pouvez faire dépend de vos droits. Si vous ne pouvez pas créer d'éléments dans le flux de travail, les boutons **Ajouter une étape** et **Ajouter une transition** ne sont pas affichés.
- L'éditeur est disponible à partir de Joomla 6.1.
