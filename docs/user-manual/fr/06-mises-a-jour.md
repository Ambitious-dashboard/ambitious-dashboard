# Mises à jour <a id="mises-a-jour"></a>

Ce chapitre explique comment le plugin cherche une nouvelle version d'Ambitious Dashboard, comment tu peux l'installer, et comment revenir en arrière.

Les mises à jour se trouvent dans Réglages, section **Mises à jour**. Le plugin n'accepte que le manifeste de mise à jour **signé** publié avec la version, et l'assistant **AmbitiousUpdater** affiche la progression et remplace les fichiers. Ce mécanisme a été essayé par le mainteneur dans SimHub pour la 0.4.2. La mise à jour depuis une 0.4.2 installée vers la 0.5.0 n'a pas encore été essayée (voir [Fonctions et statuts](91-fonctions-statuts.md#fonctions-statuts)).

## En bref <a id="mises-a-jour-bref"></a>

- Le plugin vérifie s'il existe une nouvelle version **au plus toutes les 24 heures**, et à ta demande avec « Vérifier maintenant ».
- **Rien ne se télécharge ni ne s'installe sans ton accord.** Chaque étape importante demande une confirmation.
- Un fichier téléchargé est contrôlé avant tout remplacement ; s'il ne correspond pas à ce qui est annoncé, il est supprimé et rien n'est installé.
- Si la nouvelle version ne démarre pas, la version précédente est remise automatiquement.
- Le plugin n'accepte qu'un manifeste de mise à jour **signé** : si la signature ne peut pas être vérifiée, rien n'est téléchargé.
- Tu peux revenir à la version précédente à la main. Le retour peut restaurer les fichiers sauvegardés du plugin et du dashboard.
- Les **préversions** (bêta) sont publiées sur la page des versions du dépôt public, à télécharger à la main. Le canal Bêta du plugin se replie sur Stable et l'indique tant que le manifeste ne propose pas de bêta.
- L'installeur est publié sur la page des versions. Voir [Installation](02-installation.md#installation-etat).

## Ce que la page affiche <a id="mises-a-jour-page"></a>

Ouvre Réglages, section **Mises à jour**. Elle montre :

- à gauche : la **version installée**, l'heure de la dernière vérification, le bouton **Vérifier maintenant** et les **réglages des mises à jour** (« Vérifier à l'ouverture du plugin » et le canal) ;
- à droite : l'état de la recherche, et les **dépendances** (voir [Dépendances : NeoRed](#mises-a-jour-dependances)).

![Capture d’écran de la page Mises à jour des Réglages : version installée et réglages](../img/updates-ok-fr.png)

*Mises à jour : capture dans SimHub (0.5.0) faite avant la publication ; la page indique donc que la version installée est plus récente que la dernière version publique.*

Un badge résume l'état : « Pas encore vérifié », « Vérification », « À jour », « Mise à jour disponible », « Téléchargement », « Fichier vérifié », « Prête à installer », « En attente de SimHub », « Terminé », « Hors ligne », « Erreur », « Échec », « SimHub trop ancien », « Reprise nécessaire ».

## Vérifier s'il existe une nouvelle version <a id="mises-a-jour-verifier"></a>

### Vérification automatique <a id="mises-a-jour-auto"></a>

- Si l'interrupteur **Vérifier à l'ouverture du plugin** est activé, le plugin vérifie quand tu l'ouvres, à condition que la dernière vérification date de plus de 24 heures. Sinon la page dit : « Aucune vérification : la dernière est récente. »
- Si tu le désactives, plus aucune vérification ne part toute seule : l'heure de « Dernière vérification » ne change pas tant que tu ne cliques pas sur « Vérifier maintenant ». Ce réglage est conservé après un redémarrage de SimHub.
- La vérification ne fait que lire le numéro de la dernière version publiée sur GitHub. Elle ne télécharge ni n'installe rien.

### Vérification à la demande <a id="mises-a-jour-manuelle"></a>

1. Clique sur **Vérifier maintenant**. Le badge passe à « Vérification ».
2. Le résultat est l'un de ceux-ci :
   - « Tu es à jour. »
   - « Une nouvelle version est disponible. Rien n'est téléchargé tant que tu n'as pas accepté. » : la version, sa date (« Publiée le … ») et ses notes s'affichent.
   - une erreur : voir [Dépannage](07-depannage.md#depannage-maj).
3. « Vérifier maintenant » ignore le délai de 24 heures.

## Installer une mise à jour du plugin, pas à pas <a id="mises-a-jour-installer"></a>

Avant la toute première mise à jour, copie le dossier `%LocalAppData%\AmbitiousDashboard\` (profil, réglages, brouillon, sauvegardes) dans un endroit de ton choix, SimHub fermé : c'est une précaution.

1. Quand une version est proposée, lis ses notes.
2. Clique sur **Télécharger la mise à jour**. Une barre de progression s'affiche ; **Annuler le téléchargement** l'arrête. À la fin, le plugin contrôle le fichier (somme de contrôle et taille). Le badge passe à « Fichier vérifié » : **rien n'est encore remplacé**.
3. Enregistre ce que tu fais dans SimHub, puis clique sur **Fermer SimHub et installer**.
4. Le plugin pose une question : « SimHub va se fermer puis redémarrer tout seul avec la version … Enregistre d'abord ce que tu fais dans SimHub. Confirmer ? » Clique sur **Confirmer**. **Annuler** abandonne : SimHub reste ouvert et aucun fichier n'est remplacé.
5. Le badge passe à « En attente de SimHub » et la page indique que la mise à jour est en cours dans AmbitiousUpdater. SimHub se ferme tout seul (attendu : en moins d'une minute), AmbitiousUpdater affiche la progression et remplace les fichiers du plugin, puis SimHub se relance tout seul. Durée attendue : moins de 3 minutes, sans autre geste de ta part.
6. Rouvre la section **Mises à jour** : la version installée est la nouvelle, le badge dit « À jour » et la carte « Dernière mise à jour » dit : « Mise à jour terminée : la nouvelle version a démarré correctement. »

Tes profils et tes réglages du plugin ne sont pas touchés. Si SimHub ne se ferme pas à temps, la page dit : « SimHub ne s'est pas fermé à temps. Rien n'a été modifié. Ferme SimHub toi-même, puis réessaie. »

Si tu préfères un installeur, les boutons **Télécharger l'installeur** puis **Ouvrir l'installeur** existent sur la page ; ils supposent qu'un installeur ait été publié avec la version. Tu peux aussi le télécharger toi-même sur la page des versions.

## Mettre à jour le dashboard <a id="mises-a-jour-dashboard"></a>

Quand une version contient un nouveau dashboard, la page affiche une carte « dashboard prêt ».

1. Clique sur **Installer le dashboard**.
2. Le plugin demande : « Le dashboard … va être installé. Si tu as retouché l'ancien, une copie de secours est faite d'abord. Confirmer ? »
3. Clique sur **Confirmer**. Un message de réussite s'affiche ; l'état se vérifie dans l'onglet **Installation** (voir [Installation](04-pages.md#page-install)).
4. La mise à jour archive les anciennes versions officielles vérifiées du dashboard. Vérifie ensuite le dashboard affecté à ton appareil dans SimHub : il faudra peut-être le sélectionner de nouveau. La section Installation donne les étapes.

Le plugin conserve au plus 10 jeux de sauvegarde. Cette fonction est à prouver en recette.

## Passer de la 0.4.2 à la 0.5.0 <a id="mises-a-jour-depuis-042"></a>

> Tant que la 0.5.0 est en bêta, le plugin ne la propose pas : installe-la avec l'installeur de la [pré-version](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/tag/v0.5.0-beta).

1. La mise à jour installe « Ambitious Dashboard 0.5.0 ». Le plugin le signale comme ancienne version.
2. Dans **Réglages**, section **Installation**, installe le dashboard à la résolution de ton écran, puis archive les anciennes versions.
3. Dans SimHub, **réaffecte le dashboard à ton écran**.

Tes réglages sont conservés ; les alertes que tu avais désactivées le restent. Ce parcours n'a pas encore été essayé depuis une 0.4.2 installée.

## Revenir à la version précédente <a id="mises-a-jour-retour"></a>

Après une mise à jour, le plugin garde sur ton PC une copie de la version précédente. La section **Version précédente** de la page l'indique, et tu peux y revenir **sans connexion**. Si aucune sauvegarde valide n'existe, la page dit : « Aucune sauvegarde locale valide de la version précédente n'est disponible. »

1. Clique sur **Retour à la version précédente**.
2. Lis la question : « SimHub va se fermer, la version … sera remise, puis SimHub redémarrera. Confirmer ? » Clique sur **Confirmer**.
3. SimHub redémarre avec l'ancienne version.

**Le retour peut aussi remettre le dashboard.** Quand une sauvegarde du dashboard existe, la page propose de restaurer le plugin et les dashboards sauvegardés, et dit : « Le plugin et le dashboard précédents ont été restaurés. » Sans sauvegarde de dashboard, seuls les fichiers du plugin sont remis : remets alors le dashboard qui correspond depuis la section **Installation**.

## Si le démarrage de la nouvelle version échoue <a id="mises-a-jour-echec"></a>

L'assistant de mise à jour garde une copie de secours des fichiers remplacés. Après le redémarrage de SimHub, il attend environ 2 minutes que la nouvelle version signale qu'elle a bien démarré.

- Si elle le signale : « Mise à jour terminée : la nouvelle version a démarré correctement. »
- Sinon, l'assistant ferme SimHub (sans le forcer), remet les fichiers précédents et relance SimHub. À la réouverture, la page dit : « La nouvelle version n'a pas démarré correctement. La version précédente a été remise automatiquement. » Le bouton **Ouvrir le dossier des copies** aide.
- Si SimHub ne peut pas être fermé : « Ferme SimHub, puis remets la version précédente » ; le badge est « Reprise nécessaire » et le bouton **Remettre la version précédente** est proposé.
- Si une mise à jour a été interrompue (coupure de courant, fermeture forcée), la page le détecte et propose la même reprise.

Cette protection est à prouver en recette ; c'est l'une des fonctions que la recette doit essayer en dernier, avec un échec simulé.

## Canal Stable et canal Bêta <a id="mises-a-jour-canal"></a>

Le réglage **Canal** propose **Stable** et **Bêta**. Le canal Bêta propose des versions d'essai, moins éprouvées ; rien ne s'installe sans ton accord. Quand le manifeste publié ne contient pas de bêta, la page dit : « Aucune version bêta n'est publiée. Le résultat du canal stable est affiché. » Les préversions publiées sur la page des versions du dépôt public se téléchargent à la main. Le canal choisi est conservé après un redémarrage.

## Dépendances : NeoRed <a id="mises-a-jour-dependances"></a>

La section **Dépendances** de la page, comme celle de la section Installation de Réglages, montre l'état du plugin NeoRed, dont le dashboard a besoin pour lire les données de Le Mans Ultimate (voir [Dépendances](02-installation.md#installation-dependances)).

- **Détecté** : la carte indique « Présent » et la version trouvée. « Présent » veut dire : fichier trouvé et assez récent ; le plugin ne vérifie pas que tu l'as activé dans SimHub.
- **Absent ou trop ancien** : la carte crédite l'auteur (Haagel), donne sa **Page officielle**, et propose **Comment l'installer** et **Ouvrir le dossier SimHub**. Quand la version fournie est là, elle propose aussi de la copier : voir [Dépendances](02-installation.md#installation-dependances). La page précise : « Ambitious Dashboard ne télécharge rien pour ce plugin : sa carte dit comment l'installer. »
- **Aucun téléchargement** : Ambitious Dashboard ne télécharge rien à ta place pour cette dépendance.

Le plugin contient un mécanisme de téléchargement de dépendances, mais il est **désactivé** : rien n'est téléchargé. (à prouver en recette)

## Droits d'administrateur <a id="mises-a-jour-admin"></a>

Si SimHub est installé dans un dossier protégé (par exemple `C:\Program Files (x86)\SimHub`), le remplacement des fichiers peut demander les droits d'administrateur.

1. La page dit : « Ce dossier demande les droits d'administrateur. Tu peux les autoriser, ou recopier les fichiers à la main à la place. »
2. Clique sur **Autoriser et installer** : Windows te demande l'autorisation, après une question de confirmation du plugin.
3. Si tu refuses l'invite de Windows, rien n'est modifié et SimHub reste ouvert : « Ce dossier demande les droits d'administrateur. Rien n'a été modifié. »

Cette demande n'est faite qu'après un échec d'écriture et avec ton accord. Tu peux aussi utiliser l'installeur publié, ou recopier les trois fichiers à la main (voir [Installation](02-installation.md#installation-manuelle)).

## Ce que la somme de contrôle garantit <a id="mises-a-jour-integrite"></a>

Avant de remplacer un fichier, le plugin compare sa somme de contrôle (SHA-256) et sa taille à celles qui ont été publiées avec la version. Si elles diffèrent : « Fichier refusé : il ne correspond pas à la somme de contrôle ou à la taille publiées. Rien n'a été installé et le fichier a été supprimé. »

La page le dit : **« Les mises à jour GitHub exigent un manifeste signé. Les fichiers téléchargés sont vérifiés avec les empreintes de ce manifeste. »** Le manifeste est signé avec une clé dont la partie publique est intégrée au plugin : si la signature ne peut pas être vérifiée, le plugin le dit (« La signature du manifeste de mise à jour n'a pas pu être vérifiée. ») et ne télécharge rien. L'installeur et les fichiers eux-mêmes ne sont pas signés : Windows peut afficher un avertissement.

Le plugin refuse aussi une version plus ancienne que celle que tu as déjà installée ou déjà vue, et une version qui demande un SimHub plus récent que le tien (badge « SimHub trop ancien » : « Mets SimHub à jour, puis vérifie à nouveau »).

La seule connexion prévue est celle des mises à jour, vers GitHub : la vérification n'envoie que le numéro de version du plugin dans l'identifiant de la requête, et le téléchargement ne part que si tu l'acceptes. Le plugin n'envoie aucune autre donnée, aucune statistique d'usage. (à prouver en recette)

## Ce qui n'est pas prouvé <a id="mises-a-jour-statut"></a>

- La vérification et le téléchargement de la 0.5.0 sur une version réellement publiée se font après sa publication.
- La mise à jour depuis une 0.4.2 installée.

Le détail des lignes de recette est dans [Fonctions et statuts](91-fonctions-statuts.md#fonctions-statuts).
