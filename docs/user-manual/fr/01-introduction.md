# Introduction <a id="introduction"></a>

Ce manuel t'explique Ambitious Dashboard, pas à pas, en langage de pilote.
Il existe en français et en anglais.
Les deux versions ont la même structure.

## Ce que fait Ambitious Dashboard <a id="introduction-quoi"></a>

Ambitious Dashboard est un plugin pour SimHub.
Il sert à afficher un dashboard sur l'écran de ton volant pendant que tu roules dans Le Mans Ultimate.
Le dashboard a une taille fixe de 850 × 480 pixels.

Le produit a deux parties.

| Partie | Ce que c'est | Où tu la vois |
|---|---|---|
| Le plugin | Une interface dans SimHub, avec 5 pages | Le menu de gauche de SimHub, entrée « Ambitious Dashboard » |
| Le dashboard | Les écrans affichés sur ton volant (Course, Relatif…) | L'écran de ton volant, après l'avoir affecté à ton appareil |

Le plugin sert à installer le dashboard, à le régler et à le garder à jour.
Il détecte aussi ta voiture et ses profils.
Il te laisse associer les boutons de ton volant.

## Ce dont tu as besoin <a id="introduction-prerequis"></a>

| Élément | Précision |
|---|---|
| Windows | Le système sur lequel tourne SimHub |
| SimHub | Testé avec SimHub 9.13.5 (relevé du 2026-11-23) |
| Le Mans Ultimate | Le seul jeu pris en charge |
| Le plugin LMU_NeoRedPlugin (par Haagel) | Il fournit des données du jeu au dashboard. Voir [Installer le plugin dont dépend le dashboard](02-installation.md#installation-dependances) |
| Un appareil qui affiche un dashboard SimHub | Un volant à écran, ou un écran dédié |

## Où en est le produit <a id="introduction-etat"></a>

Ce manuel décrit la version 0.4.2, publiée sur la page des versions du dépôt public. Lis cette section avant de te fier à une fonction.

- Plusieurs chapitres datent de la 0.3 et n'ont pas été entièrement réécrits. Les mentions « à prouver en recette » viennent de cette époque : depuis, de nombreuses fonctions ont été essayées dans SimHub par le mainteneur, lot par lot, de la 0.4.0 à la 0.4.2. Le tableau [Fonctions et statuts](91-fonctions-statuts.md#fonctions-statuts) n'est pas encore remis à jour : il peut afficher « à prouver » pour une fonction déjà essayée.
- Les captures viennent d'un banc d'essai hors SimHub, avec des données d'exemple. Certaines montrent une version précédente de l'interface.
- Aucune capture réelle du dashboard sur un volant n'existe dans ce manuel. Les images du dashboard sont des aperçus dessinés par le Studio.
- L'installeur et les mises à jour sont décrits dans [Installation](02-installation.md#installation) et [Mises à jour](06-mises-a-jour.md#mises-a-jour).
- Depuis la 0.4.2, l'Installation, les Mises à jour et les Langues sont des sections de la page Réglages, et l'onglet Diagnostic n'existe plus.

## Comment lire ce manuel <a id="introduction-lire"></a>

| Tu veux… | Va à |
|---|---|
| Installer le produit | [Installation](02-installation.md#installation) |
| Tout régler pour la première fois | [Première configuration](03-premiere-configuration.md#premiere-configuration) |
| Comprendre une page du plugin | [Les pages du plugin](04-pages.md#pages) |
| Changer les couleurs, les textes, les images | [Personnalisation](05-personnalisation.md#personnalisation) |
| Mettre à jour | [Mises à jour](06-mises-a-jour.md#mises-a-jour) |
| Résoudre un problème | [Dépannage](07-depannage.md#depannage) |
| Trouver une réponse rapide | [Questions fréquentes](08-faq.md#faq) |
| Comprendre un mot | [Glossaire](90-glossaire.md#glossaire) |

La mention « à prouver en recette » signale une fonction dont l'essai n'est pas consigné dans ce manuel.
Un texte entre guillemets « comme ceci » reproduit un texte de l'interface du plugin.

## Les 5 pages en un coup d'œil <a id="introduction-pages"></a>

Le plugin a 5 pages, dans cet ordre.
Elles sont décrites une par une dans [Les pages du plugin](04-pages.md#pages).

| Page | À quoi elle sert | Détail |
|---|---|---|
| Accueil | Voir où tu en es : jeu, voiture, classe, profil, dashboard | [Accueil](04-pages.md#page-home) |
| Studio | Régler les couleurs, les textes et les images du dashboard | [Studio](04-pages.md#page-studio) |
| Boutons | Choisir ce que fait chaque bouton de ton volant | [Boutons](04-pages.md#page-buttons) |
| Véhicule | Gérer les profils et les règles qui associent une voiture à un profil | [Véhicule](04-pages.md#page-vehicle) |
| Réglages | Sections Installation (installer le dashboard et vérifier ce dont il dépend), Mises à jour (vérifier et installer une nouvelle version) et Langues. Une section Développeur apparaît après activation du mode développeur | [Installation](04-pages.md#page-install), [Mises à jour](04-pages.md#page-updates), [Réglages](04-pages.md#page-settings) |
