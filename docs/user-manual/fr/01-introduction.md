# Introduction <a id="introduction"></a>

Ce manuel t'explique Ambitious Dashboard, pas à pas, en langage de pilote.
Il existe en français et en anglais.
Les deux versions ont la même structure.

## Ce que fait Ambitious Dashboard <a id="introduction-quoi"></a>

Ambitious Dashboard est un plugin pour SimHub.
Il sert à afficher un dashboard sur l'écran de ton volant pendant que tu roules dans Le Mans Ultimate.
Le plugin installe le dashboard à la résolution de ton écran : 800×480, 854×480, 1024×600, 1280×400, 480×480 ou 800×800. Pour une autre taille, il prend la forme la plus proche.

Le produit a deux parties.

| Partie | Ce que c'est | Où tu la vois |
|---|---|---|
| Le plugin | Une interface dans SimHub | Le menu de gauche de SimHub, entrée « Ambitious Dashboard » |
| Le dashboard | Les écrans affichés sur ton volant (Course, Relatif…) | L'écran de ton volant, après l'avoir affecté à ton appareil |

Le plugin sert à installer le dashboard, à le régler et à le garder à jour.
Il choisit aussi un profil selon ta voiture.
Il te laisse associer les boutons de ton volant.

## Ce dont tu as besoin <a id="introduction-prerequis"></a>

| Élément | Précision |
|---|---|
| Windows | Le système sur lequel tourne SimHub |
| SimHub | Testé avec SimHub 9.13.5 (relevé du 2026-11-23) |
| Le Mans Ultimate | Le seul jeu pris en charge |
| NeoRed LMU Data Plugin (par Haagel) | Il fournit au dashboard des données du jeu (énergie et pneus). Voir [Installer le plugin dont dépend le dashboard](02-installation.md#installation-dependances) |
| Un appareil qui affiche un dashboard SimHub | Un volant à écran, ou un écran dédié |

## Où en est le produit <a id="introduction-etat"></a>

Ce manuel décrit la version 0.5.4. Lis cette section avant de te fier à une fonction. Les captures datent de la 0.5.0, 0.5.1 ou plus tard selon la page : un écran peut avoir un peu changé depuis.

- Sur un volant, seul le format 854×480 a été essayé. Les cinq autres résolutions ne sont vérifiées que sur captures.
- La mise à jour de la 0.5.3 vers la 0.5.4 par le canal Bêta a été essayée. La page Carburant, le calcul de fin de course et l'animation de la batterie restent à vérifier en course réelle.
- Les images du dashboard sont des aperçus dessinés par le Studio. Aucune photo ni capture d'un volant réel n'est dans ce manuel.
- La mention « à prouver en recette » signale une fonction dont l'essai n'est pas consigné dans ce manuel. Le tableau [Fonctions et statuts](91-fonctions-statuts.md#fonctions-statuts) date d'avant la 0.5.0 : il peut afficher « à prouver » pour une fonction déjà essayée.

## Comment lire ce manuel <a id="introduction-lire"></a>

| Tu veux… | Va à |
|---|---|
| Installer le produit | [Installation](02-installation.md#installation) |
| Tout régler pour la première fois | [Première configuration](03-premiere-configuration.md#premiere-configuration) |
| Comprendre une page du plugin | [Les pages du plugin](04-pages.md#pages) |
| Changer la disposition, les couleurs, les alertes, les profils | [Personnalisation](05-personnalisation.md#personnalisation) |
| Mettre à jour | [Mises à jour](06-mises-a-jour.md#mises-a-jour) |
| Résoudre un problème | [Dépannage](07-depannage.md#depannage) |
| Trouver une réponse rapide | [Questions fréquentes](08-faq.md#faq) |
| Comprendre un mot | [Glossaire](90-glossaire.md#glossaire) |

Un texte entre guillemets « comme ceci » reproduit un texte de l'interface du plugin.

## Les pages en un coup d'œil <a id="introduction-pages"></a>

Le plugin a quatre onglets, plus l'onglet « Assistant » tant qu'une étape du premier démarrage manque.
Ils sont décrits un par un dans [Les pages du plugin](04-pages.md#pages).

| Page | À quoi elle sert | Détail |
|---|---|---|
| Assistant | Le premier démarrage, en quatre étapes | [Assistant](04-pages.md#page-assistant) |
| Studio | Disposition, thèmes, alertes, profils | [Studio](04-pages.md#page-studio) |
| Commandes | Choisir ce que fait chaque bouton de ton volant | [Commandes](04-pages.md#page-buttons) |
| Voitures | Les règles qui associent une voiture à un profil | [Voitures](04-pages.md#page-vehicle) |
| Réglages | Sections Installation, Mises à jour et Langues | [Installation](04-pages.md#page-install), [Mises à jour](04-pages.md#page-updates), [Réglages](04-pages.md#page-settings) |
