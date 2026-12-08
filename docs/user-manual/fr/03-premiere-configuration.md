# Première configuration <a id="premiere-configuration"></a>

Ce chapitre te guide de l'installation jusqu'au premier tour avec le dashboard.
Il suppose que le plugin est installé et activé : voir [Installation](02-installation.md#installation).
Chaque étape est « à prouver en recette ».

## Vue d'ensemble <a id="config-ensemble"></a>

| Étape | Ce que tu fais | Où |
|---|---|---|
| 1 | Ouvrir le plugin dans SimHub | Menu de gauche de SimHub |
| 2 | Vérifier SimHub et le plugin dont dépend le dashboard | Page Installation |
| 3 | Installer le dashboard | Page Installation ou Accueil |
| 4 | Affecter le dashboard à ton appareil | SimHub, écran « Devices » |
| 5 | Lancer le jeu et vérifier la détection | Pages Accueil et Véhicule |
| 6 | Associer les boutons de ton volant | Page Boutons |
| 7 | Personnaliser (facultatif) | Page Studio |

## Étape 1 : ouvrir le plugin <a id="config-ouvrir"></a>

1. Lance SimHub.
2. Dans le menu de gauche, ouvre « Ambitious Dashboard ».
3. La page Accueil s'ouvre en premier.
4. Le bloc « Où en suis-je ? » résume l'état : la voiture détectée, le dashboard et la version du plugin.
5. Quand une mise à jour t'attend, la page « Mises à jour » le dit. L'Accueil n'en parle pas.

Tu peux changer de page en cliquant sur un onglet.
Tu peux aussi utiliser le clavier : Tab passe d'un élément au suivant, les flèches gauche et droite passent d'un onglet à l'autre quand la barre d'onglets a le focus. Il n'y a pas de raccourci pour changer de page.
Ces touches sont « à prouver en recette ».

## Étape 2 : vérifier SimHub et la dépendance <a id="config-dependance"></a>

1. Ouvre la page Installation.
2. À droite, regarde la carte « SimHub ». Elle doit dire « Compatible ».
3. Regarde la carte « NEORED LMU DATA PLUGIN ».
4. Si elle dit « Absent », installe le plugin : voir [Installer le plugin dont dépend le dashboard](02-installation.md#installation-dependances).
5. Quand elle dit « Présent », passe à l'étape suivante.

## Étape 3 : installer le dashboard <a id="config-installer"></a>

1. Sur la page Installation, regarde la carte « Ambitious Dashboard ».
2. Si elle dit « Non installé », clique sur « Installer ».
3. Clique ensuite sur « Confirmer ».
4. Attends la fin de la copie.
5. La carte doit dire « Conforme ».

Si SimHub n'est pas détecté, utilise « Ouvrir dans SimHub ».
Le plugin prépare alors le fichier du dashboard.
Dans Dash Studio, utilise « Importer » avec ce fichier.

## Étape 4 : affecter le dashboard à ton appareil <a id="config-affecter"></a>

Cette étape se fait dans SimHub, pas dans le plugin.
Le plugin affiche une aide : sur la page Installation, clique sur « Affecter à l'appareil » (juste après une installation, l'Accueil propose « Voir les instructions », qui t'y mène).
Les étapes ci-dessous reprennent cette aide.
Elles sont indicatives : l'écran « Devices » peut varier selon ton appareil.

1. Dans le menu de gauche de SimHub, ouvre « Devices ».
2. Choisis ton appareil (écran ou volant).
3. Ouvre la liste des dashboards de cet appareil.
4. Choisis le dashboard dont le nom commence par « Ambitious Dashboard » et porte le numéro de version installé.
5. Vérifie l'affichage sur l'appareil.
6. Si le dashboard n'est pas dans la liste, redémarre SimHub toi-même.

Après chaque mise à jour du dashboard, refais cette affectation.
Le nom du dossier porte le numéro de version.

## Étape 5 : lancer le jeu et vérifier la détection <a id="config-detection"></a>

1. Lance Le Mans Ultimate.
2. Va en piste avec une voiture.
3. Ouvre la page Accueil.
4. Le bloc « Où en suis-je ? » doit montrer le jeu, la voiture, la classe et le profil.
5. La pastille « Détectée » apparaît quand la voiture est lue.
6. Vérifie dans SimHub que le dashboard Ambitious est bien affiché.

À noter :

- Le catalogue de voitures livré est très court. Une voiture qu'il ne connaît pas est classée « Inconnue » et reçoit un profil neutre.
- Les classes Hypercar, LMP2 et LMGT3 sont « à prouver en recette ».
- Les capacités de la voiture (hybride, ABS, antipatinage, régénération, boost) restent « Inconnu » tant qu'elles ne sont pas mesurées.

Pour changer le profil d'une voiture, ouvre la page [Véhicule](04-pages.md#page-vehicle).

## Étape 6 : associer les boutons de ton volant <a id="config-boutons"></a>

La règle est « un écran = un bouton ».
Chaque écran du dashboard peut avoir son bouton sur ton volant.
L'association se fait dans SimHub, dans « Controls and events ».

1. Ouvre la page [Boutons](04-pages.md#page-buttons).
2. Sur chaque ligne, repère le nom de l'action.
3. Dans SimHub, ouvre « Controls and events ».
4. Choisis un bouton de ton volant, puis l'action Ambitious voulue.
5. Pour utiliser une touche du clavier, active d'abord les contrôles clavier. Ils sont désactivés par défaut dans SimHub.
6. Reviens sur la page Boutons. L'écran courant et la dernière action suivent chaque appui.

Tous les boutons sont des hypothèses non prouvées : « à prouver en recette ».
Le détail est dans [Boutons](04-pages.md#page-buttons).

## Étape 7 : personnaliser (facultatif) <a id="config-personnaliser"></a>

Le Studio change les couleurs, les textes, les tailles et les images.
Rien n'est appliqué avant de cliquer sur « Enregistrer ».
Tu peux toujours revenir au réglage d'origine.

1. Ouvre la page [Studio](04-pages.md#page-studio).
2. Choisis un thème dans « Palette de rôles ».
3. Ou clique un élément de l'aperçu pour le régler seul.
4. Clique sur « Enregistrer ».

Le détail est dans [Personnalisation](05-personnalisation.md#personnalisation).
L'effet sur le dashboard dans SimHub est « à prouver en recette ».

## La langue de l'interface <a id="config-langue"></a>

L'interface du plugin existe en français et en anglais.
Elle suit la langue configurée dans SimHub, et se rafraîchit sans redémarrer SimHub.
Le français de France affiche l'interface en français ; toutes les autres langues l'affichent en anglais.
La section Langues de Réglages indique la langue détectée. Elle est en lecture seule : tu changes la langue dans SimHub.

## Et si quelque chose ne va pas ? <a id="config-depannage"></a>

- Le dashboard n'apparaît pas : ouvre [Dépannage](07-depannage.md#depannage).
- Une valeur reste « — » : ouvre [Dépannage](07-depannage.md#depannage).
- Un bouton n'a aucun effet : ouvre [Dépannage](07-depannage.md#depannage).
- Une question rapide : ouvre [Questions fréquentes](08-faq.md#faq).
