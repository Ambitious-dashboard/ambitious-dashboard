# Fonctions et statuts <a id="fonctions-statuts"></a>

Ce chapitre dit, fonction par fonction, ce qui est **prouvé** et ce qui reste **à prouver en recette**. Il est la référence de tous les autres chapitres : quand un chapitre écrit « à prouver en recette », la fonction concernée figure ici.

## Comment lire le tableau <a id="fonctions-statuts-lecture"></a>

- **Fonction** : ce que le plugin est censé faire.
- **Page** : l'endroit du manuel où la fonction est décrite.
- **Statut** : « prouvé » seulement si toutes les lignes de recette citées ont été exécutées et signées avec le résultat OK ; sinon « à prouver en recette ». Aucune fonction de ce tableau n'est marquée « prouvé ».
- **Lignes du cahier** : les identifiants des lignes de la fiche de recette finale qui servent à prouver la fonction. Le lot d'origine se lit dans l'identifiant (par exemple « R-L5-… » pour le suivi des voitures). Les lignes marquées P concernent le plugin, celles marquées D concernent le dashboard.

« À prouver en recette » veut dire : le comportement est décrit d'après le code et les textes du plugin, des essais automatiques existent pour une partie, mais cette ligne n'est pas consignée comme essayée dans SimHub. **Ce tableau reprend le cahier de la 0.3 :** beaucoup de fonctions ont été essayées depuis par le mainteneur, et les lots de la 0.5.0 ont leurs propres fiches de recette, sans que ce tableau le dise.

## Tableau des fonctions <a id="fonctions-statuts-tableau"></a>

| Fonction | Page | Statut | Lignes du cahier |
|---|---|---|---|
| Reprise du profil d'une version 0.2 au démarrage | [Questions fréquentes](08-faq.md#faq-migration) | à prouver en recette | R-L2-P01 |
| Réglages conservés après un redémarrage de SimHub | [Studio](04-pages.md#page-studio) | à prouver en recette | R-L2-P09, R-L8-P09 |
| Langue de l'interface (suit SimHub, français ou anglais) | [Questions fréquentes](08-faq.md#faq-langue) | à prouver en recette | R-L4-P13, R-L5-P14, R-L6-P10 |
| Fenêtre du plugin : onglets, souris, clavier, redimensionnement | [Assistant](04-pages.md#page-assistant) | à prouver en recette | R-L3-P02, R-L3-P03, R-L3-P05 |
| Détection du jeu, de la voiture et de la classe | [Assistant](04-pages.md#page-assistant) | à prouver en recette | R-L5-P01, R-L5-P02, R-L5-P03 |
| Profils par classe et règles d'association | [Voitures](04-pages.md#page-vehicle) | à prouver en recette | R-L5-P07, R-L5-P16, R-L5-P17 |
| Reconnaissance des classes LMP2 et Hypercar | [Voitures](04-pages.md#page-vehicle) | à prouver en recette | R-L5-P02 |
| Export et import des règles de voitures | [Voitures](04-pages.md#page-vehicle) | à prouver en recette | R-L5-P09 |
| Installer, vérifier et réparer le dashboard | [Installation](04-pages.md#page-install) | à prouver en recette | R-L4-P01, R-L4-P02, R-L4-P03, R-L4-P04 |
| Mettre à jour le dashboard installé (anciennes versions conservées) | [Installation](04-pages.md#page-install) | à prouver en recette | R-L4-P08 |
| Désinstaller le dashboard (avec copie de sauvegarde) | [Installation](04-pages.md#page-install) | à prouver en recette | R-L4-P09 |
| Consigne d'affectation du dashboard à l'appareil | [Installation](04-pages.md#page-install) | à prouver en recette | R-L4-P11, R-L4-D02 |
| Détection de NeoRed et installation depuis sa page officielle (aucun téléchargement par le plugin) | [Installation](04-pages.md#page-install) | à prouver en recette | R-L4-P07, R-L10-P09, R-L10-P17 |
| NeoRed fourni avec les versions d'essai : copie et remplacement après confirmation | [Installation](04-pages.md#page-install) | à prouver en recette | R-L17-P08, R-L17-P09, R-L17-P11 |
| Lecture de la version de SimHub | [Installation](04-pages.md#page-install) | à prouver en recette | R-L17-P07 |
| Un seul titre dans SimHub | [Assistant](04-pages.md#page-assistant) | à prouver en recette | R-L17-P04, R-L17-P05 |
| Boutons : un écran = un bouton, association dans SimHub | [Boutons](04-pages.md#page-buttons) | à prouver en recette | R-L6-P01, R-L6-P02 |
| Appui long et délai d'appui | [Boutons](04-pages.md#page-buttons) | à prouver en recette | R-L6-P03, R-L6-P07 |
| Affichage de l'écran demandé sur le volant | [Boutons](04-pages.md#page-buttons) | à prouver en recette | R-L6-D01 |
| Studio : réglage d'un élément (texte, taille, titre, source, couleur) | [Studio](04-pages.md#page-studio) | à prouver en recette | R-L8-P01, R-L8-P02 |
| Studio : thèmes et palette | [Studio](04-pages.md#page-studio) | à prouver en recette | R-L8-P03, R-L8-P12 |
| Studio : fonds d'écran et logo | [Studio](04-pages.md#page-studio) | à prouver en recette | R-L8-P08 |
| Studio : logo de la page de veille choisi, placé et rétabli en cliquant dessus | [Studio](04-pages.md#page-studio) | à prouver en recette | R-L17-P06, R-L17-D01 |
| Studio : réglages propres à un profil de classe | [Studio](04-pages.md#page-studio) | à prouver en recette | R-L8-P11 |
| Studio : défaire, refaire, brouillon retrouvé | [Studio](04-pages.md#page-studio) | à prouver en recette | R-L8-P05, R-L8-P09 |
| Studio : export et import des profils | [Studio](04-pages.md#page-studio) | à prouver en recette | R-L8-P04, R-L8-P07 |
| Réglages du Studio reflétés dans le dashboard en jeu | [Les écrans du dashboard](05-personnalisation.md#personnalisation-ecrans) | à prouver en recette | R-L8-D01, R-L8-D02, R-L8-D04 |
| Valeurs du dashboard : liaisons, « — » et jamais « 0 » | [Les écrans du dashboard](05-personnalisation.md#personnalisation-ecrans) | à prouver en recette | R-L7-D03, R-L9-D01 |
| Écrans de veille, bilan du tour, limiteur, drapeaux et alertes | [Les écrans du dashboard](05-personnalisation.md#personnalisation-ecrans) | à prouver en recette | R-L9-D03, R-L9-D06, R-L9-D10 |
| Vérification des mises à jour (au plus toutes les 24 heures) | [Mises à jour](04-pages.md#page-updates) | à prouver en recette | R-L10-P01, R-L10-P07, R-L10-P16 |
| Téléchargement contrôlé, fermeture et relance de SimHub | [Mises à jour](04-pages.md#page-updates) | à prouver en recette | R-L10-P03, R-L10-P03b, R-L10-P08 |
| Restauration automatique si la nouvelle version ne démarre pas | [Mises à jour](04-pages.md#page-updates) | à prouver en recette | R-L10-P04 |
| Retour à la version précédente du plugin | [Mises à jour](04-pages.md#page-updates) | à prouver en recette | R-L10-P10 |
| Hors ligne, version refusée, SimHub trop ancien | [Mises à jour](04-pages.md#page-updates) | à prouver en recette | R-L10-P05, R-L10-P14, R-L10-P15 |
| Droits d'administrateur pour une mise à jour | [Mises à jour](04-pages.md#page-updates) | à prouver en recette | R-L10-P19 |
| Canal Bêta | [Mises à jour](04-pages.md#page-updates) | à prouver en recette | R-L10-P11 |

## Ce qui n'est pas dans le tableau <a id="fonctions-statuts-absent"></a>

- Les nouveautés de la 0.5.0 : assistant, six résolutions, disposition par zones, barre du haut, alertes (emplacements, interrupteurs, tailles), profils par volant, « Copier vers », export et import `.ambitious-profiles`. Ce qui n'en a pas été essayé est signalé dans les chapitres concernés.
- La page **Réglages** (sections Installation, Mises à jour, Langues et Développeur) n'a pas de ligne dans ce tableau : ses fonctions sont décrites dans [Réglages](04-pages.md#page-settings) et dans les sections qu'elle regroupe.
- L'**installeur**, la copie manuelle, le mode silencieux et la désinstallation du plugin ne sont pas des fonctions du plugin et ne sont pas dans le tableau. L'installeur est publié sur la page des versions : voir [Installation](02-installation.md#installation-etat).
- Les images du dashboard sont des aperçus dessinés dans le Studio : une capture réelle du volant est attendue.
- La vérification de la mise à jour sur une version réellement publiée se fait après la publication de la 0.5.0.
