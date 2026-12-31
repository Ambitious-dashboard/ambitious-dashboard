# Première configuration <a id="premiere-configuration"></a>

Ce chapitre te guide de l'installation jusqu'au premier tour avec le dashboard.
Il suppose que le plugin est installé et activé : voir [Installation](02-installation.md#installation).

## Vue d'ensemble <a id="config-ensemble"></a>

| Étape | Ce que tu fais | Où |
|---|---|---|
| 1 | Ouvrir le plugin dans SimHub | Menu de gauche de SimHub |
| 2 | Vérifier SimHub et le plugin dont dépend le dashboard | Assistant, étape 1 |
| 3 | Déclarer l'écran de ton volant et installer le dashboard | Assistant, étapes 2 à 4 |
| 4 | Affecter le dashboard à ton appareil | SimHub, écran « Devices » |
| 5 | Lancer le jeu et vérifier l'affichage | Le Mans Ultimate |
| 6 | Associer les boutons de ton volant | Page Commandes |
| 7 | Personnaliser (facultatif) | Page Studio |

## Étape 1 : ouvrir le plugin <a id="config-ouvrir"></a>

1. Lance SimHub.
2. Dans le menu de gauche, ouvre « Ambitious Dashboard ».
3. Au premier lancement, l'assistant s'ouvre dans une fenêtre par-dessus le plugin.
4. Tu peux la fermer (croix ou Échap) : tant qu'une étape manque, l'onglet « Assistant » reste dans la barre.

## Étape 2 : vérifier SimHub et la dépendance <a id="config-dependance"></a>

1. La première étape de l'assistant liste Le Mans Ultimate, SimHub, le plugin et NeoRed LMU Data.
2. Le jeu n'est pas obligatoire à ce moment : « Lancez le jeu pour le détecter » ne bloque pas.
3. Si NeoRed est absent, clique sur « Installer » et confirme. Voir [Installer le plugin dont dépend le dashboard](02-installation.md#installation-dependances).
4. La ligne « Plugin mémoire partagée » dit si le plugin de LMU est là. « Installer » ou « Activer » demande ta confirmation, jeu fermé, puis copie le fichier fourni par SimHub et ajoute son entrée dans la configuration du jeu (une copie de celle-ci est gardée). Ce plugin ne bloque pas l'assistant.
5. Clique sur « Continuer ».

## Étape 3 : installer le dashboard <a id="config-installer"></a>

1. Choisis le format de l'écran de ton volant. Les volants cités sous chaque format sont des exemples.
2. Si ton écran n'est pas dans la liste, choisis « Autre écran » et saisis sa largeur et sa hauteur.
3. Tu peux donner un nom au volant, et en ajouter d'autres avec « + Ajouter un volant ».
4. À l'étape suivante, installe le dashboard et confirme.
5. À la dernière étape, « Ouvrir le Studio » ou « Terminer ».

Tu peux aussi installer le dashboard plus tard, dans Réglages, section [Installation](04-pages.md#page-install).

## Étape 4 : affecter le dashboard à ton appareil <a id="config-affecter"></a>

Cette étape se fait dans SimHub, pas dans le plugin.
Le plugin affiche une aide : dans Réglages, section Installation, clique sur « Affecter à l'appareil ».
Les étapes ci-dessous reprennent cette aide.
Elles sont indicatives : l'écran « Devices » peut varier selon ton appareil.

1. Dans le menu de gauche de SimHub, ouvre « Devices ».
2. Choisis ton appareil (écran ou volant).
3. Ouvre la liste des dashboards de cet appareil.
4. Choisis le dashboard dont le nom commence par « Ambitious Dashboard » et porte la version et la résolution installées, par exemple « Ambitious Dashboard 0.5.0 854x480 ».
5. Vérifie l'affichage sur l'appareil.
6. Si le dashboard n'est pas dans la liste, redémarre SimHub toi-même.

Après chaque mise à jour du dashboard, refais cette affectation.
Le nom du dossier porte le numéro de version.

## Étape 5 : lancer le jeu et vérifier la détection <a id="config-detection"></a>

1. Lance Le Mans Ultimate.
2. Va en piste avec une voiture.
3. Vérifie que le dashboard Ambitious est affiché sur ton volant et que ses valeurs bougent.
4. Dans la page [Voitures](04-pages.md#page-vehicle), le profil marqué « Actif » est celui qui s'applique.

À noter :

- Le catalogue de voitures livré est très court. Une voiture qu'il ne connaît pas est classée « Inconnue ».
- Les noms de classe que le jeu envoie pour LMP2, LMP3, LMGT3 et Nascar restent à confirmer : les règles en dépendent.

## Étape 6 : associer les boutons de ton volant <a id="config-boutons"></a>

La règle est « un écran = un bouton ».
L'association se fait dans SimHub, dans « Controls and events ».

1. Ouvre la page [Commandes](04-pages.md#page-buttons).
2. Sur chaque ligne, repère le nom de l'action.
3. Dans SimHub, ouvre « Controls and events ».
4. Choisis un bouton de ton volant, puis l'action Ambitious voulue.
5. Pour utiliser une touche du clavier, active d'abord les contrôles clavier. Ils sont désactivés par défaut dans SimHub.
6. Reviens sur la page Commandes. L'écran courant et la dernière action suivent chaque appui.

Le détail est dans [Commandes](04-pages.md#page-buttons).

## Étape 7 : personnaliser (facultatif) <a id="config-personnaliser"></a>

Le Studio change la disposition, les couleurs, les alertes, ton nom et ton numéro.
Rien n'est appliqué avant de cliquer sur « Enregistrer ».
Tu peux toujours revenir au réglage d'origine.

1. Ouvre la page [Studio](04-pages.md#page-studio).
2. Clique ton nom ou ton numéro dans l'aperçu et saisis-les (le dashboard est livré avec « Ambitious » et le numéro 1). L'assistant te les a déjà demandés à l'étape « Qui pilote ? ».
3. Dans « Thèmes », choisis un thème.
4. Clique sur « Enregistrer ».

Le détail est dans [Personnalisation](05-personnalisation.md#personnalisation).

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
