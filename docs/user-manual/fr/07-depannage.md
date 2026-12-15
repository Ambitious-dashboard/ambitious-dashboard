# Dépannage <a id="depannage"></a>

Ce chapitre reprend les messages que le plugin affiche quand quelque chose ne va pas, et ce que tu peux essayer. Chaque conseil est une piste, pas une garantie : plusieurs cas n'ont pas été reproduits dans SimHub (voir [Fonctions et statuts](91-fonctions-statuts.md#fonctions-statuts)). Les mots techniques sont dans le [glossaire](90-glossaire.md#glossaire).

## Avant tout <a id="depannage-avant"></a>

1. **Relis le message de la page.** Les textes du plugin disent presque toujours ce qui s'est passé et si quelque chose a été modifié (« Rien n'a été modifié » est fréquent).
2. **Relance SimHub.** Plusieurs messages le recommandent.
3. **Note la version du plugin**, affichée en haut à droite de la fenêtre (« v » suivi du numéro). Tu en auras besoin pour signaler un problème.
4. **Sauvegarde ton dossier de données** `%LocalAppData%\AmbitiousDashboard\` (SimHub fermé) avant d'essayer des manipulations plus lourdes.
5. Le plugin ne ferme ni ne relance jamais SimHub tout seul, sauf pour une mise à jour que tu as confirmée (voir [Mises à jour](06-mises-a-jour.md#mises-a-jour)).

## Le plugin ne s'affiche pas ou signale un problème <a id="depannage-plugin"></a>

Si le plugin n'apparaît pas du tout dans SimHub, reprends les étapes du chapitre [Installation](02-installation.md#installation).

### « L'interface n'a pas pu s'afficher » <a id="depannage-interface"></a>

La fenêtre du plugin montre un message simple à la place des pages, avec une ligne « Détail pour le support ». L'interface n'a pas pu se construire.

- Relance SimHub, puis rouvre le plugin.
- Si le message revient, note la ligne « Détail pour le support » et signale-le (voir [Signaler un problème](#depannage-signaler)). Le détail est aussi écrit dans le journal.

### « Le plugin n'a pas pu démarrer » ou « Le plugin a rencontré un problème » <a id="depannage-demarrage"></a>

Un bandeau dit : « Réessaie après avoir relancé SimHub. »

- Relance SimHub et regarde si le bandeau disparaît.
- Sinon, retrouve le journal du plugin (voir [Journal](#depannage-journal)) et joins-le à ton signalement.
- Sur la page Boutons, la même situation se présente ainsi : « Initialisation impossible : cette partie du plugin n'a pas pu démarrer. »

### Une page est vide <a id="depannage-page-vide"></a>

La page **Réglages** regroupe l'Installation, les Mises à jour et les Langues (voir [Réglages](04-pages.md#page-settings)). Si une section affiche « Rien à afficher pour l'instant », c'est normal : rien n'est cassé.

## Le dashboard <a id="depannage-dashboard"></a>

### Le dashboard n'apparaît pas dans la liste de SimHub <a id="depannage-dashboard-absent"></a>

1. Ouvre Réglages, section **Installation** : l'état doit être « Conforme » (voir [Installation](04-pages.md#page-install)).
2. Si le dashboard est bien installé mais absent de la liste de SimHub, **redémarre SimHub toi-même** : le plugin ne le ferme ni ne le relance jamais lors d'une installation du dashboard.
3. Le dashboard doit ensuite être **affecté à ton appareil** (écran ou volant) dans SimHub, dans « Devices ». La section Installation de Réglages donne ces étapes, indiquées comme indicatives : l'écran de SimHub peut varier selon l'appareil.
4. Après une mise à jour du dashboard, refais cette affectation : le nom du dossier porte le numéro de version.

### Les états Modifié, Corrompu, Obsolète <a id="depannage-dashboard-etat"></a>

La section Installation de Réglages compare le dashboard installé à celui qui est fourni avec le plugin.

| État affiché | Ce que ça veut dire | Ce que tu peux faire |
|---|---|---|
| Non installé | Le dashboard n'est pas encore dans SimHub. | **Installer**, puis **Confirmer**. |
| Conforme | Identique à la version du plugin. | Rien. |
| Modifié | Tu l'as retouché dans Dash Studio. | **Garder ma version**, ou **Réparer (garde une copie)** : une copie datée de ta version est faite avant de restaurer l'original. |
| Corrompu | Des fichiers manquent ou sont illisibles. | **Réparer**. |
| Obsolète | Une version plus ancienne est installée. | **Mettre à jour** : la nouvelle s'installe à côté, les anciennes et leurs retouches restent en place. |
| Non vérifié | L'état n'a pas pu être lu. | Cliquer sur **Vérifier**. |
| Archive invalide | Le dashboard fourni avec le plugin est abîmé. | Réinstaller le plugin. |

Les sauvegardes se trouvent dans le dossier de données, sous `backups\` ; le bouton « Ouvrir le dossier des sauvegardes » y mène.

### Dossier introuvable ou droits insuffisants <a id="depannage-dashboard-droits"></a>

- **« Dossier introuvable »** : SimHub n'a pas été détecté ou son dossier DashTemplates n'existe pas. Utilise **Ouvrir dans SimHub** : le plugin écrit le fichier du dashboard dans `%LocalAppData%\AmbitiousDashboard\import\`. Si rien ne s'ouvre, le message donne le chemin du fichier et le bouton « Ouvrir le dossier » ; importe-le toi-même par « Dash Studio > Importer ».
- **« Impossible d'écrire dans le dossier de SimHub »** : « Relance SimHub en administrateur pour installer le dashboard. » Le bouton « Voir comment faire » détaille la marche à suivre. L'installation est alors désactivée, mais « Ouvrir dans SimHub » reste possible.

### Des valeurs affichent « — » <a id="depannage-valeurs"></a>

Le tiret « — » veut dire « valeur indisponible », et non zéro. Cela arrive, par exemple :

- quand aucun jeu n'est lancé, ou dans les menus du jeu ;
- quand la voiture n'a pas la donnée (pas de batterie sur une voiture sans hybride) ;
- quand le plugin NeoRed, qui fournit les données de Le Mans Ultimate, est absent ou inactif : vérifie-le dans la section Installation de Réglages (« Présent » ne garantit pas que tu l'as activé dans SimHub) ;
- quand tu as choisi, dans le Studio, une source que la voiture ne fournit pas.

Le dashboard est conçu pour ne jamais afficher « 0 » à la place d'une valeur absente ; c'est à prouver en recette. Si tu vois un « 0 » trompeur, signale-le.

### Mes réglages du Studio ne se voient pas en jeu <a id="depannage-reglages"></a>

- Vérifie que la page Studio dit « Tout est enregistré » : un changement n'est appliqué qu'après **Enregistrer**.
- Vérifie que le dashboard Ambitious affiché sur ton appareil est bien celui de la version et de la résolution installées.
- Vérifie le **profil de classe** que tu as réglé et celui qui s'applique à ta voiture (page [Voitures](04-pages.md#page-vehicle)).
- Un réglage grisé « NON DISPONIBLE SUR LE VOLANT » n'agit pas sur le volant.
- L'aperçu est dessiné : il peut différer du rendu réel.

## Voiture et classe <a id="depannage-voiture"></a>

- **Ma voiture garde le profil « Par défaut »** : aucune règle ne la reconnaît. Dans la page Voitures, le testeur de règle permet de taper un nom de voiture pour voir quelle règle gagne, et « Ajouter une règle » en ajoute une (voir [Voitures](04-pages.md#page-vehicle)).
- **Classes LMP2, LMP3, LMGT3 et Nascar** : les noms exacts envoyés par le jeu restent à confirmer. Le catalogue embarqué ne contient qu'une voiture mesurée.
- **Import de règles refusé** : « Ce fichier n'est pas une liste de règles valide », « contient trop de règles », « vient d'une version plus récente » (mets le plugin à jour), « ne peut pas être lu ». Dans tous ces cas rien n'est importé ; une copie de sécurité de tes règles est faite avant tout import accepté.

## Les boutons <a id="depannage-boutons"></a>

| Ce que tu vois | Ce que ça veut dire | Piste |
|---|---|---|
| « Aucun appui de bouton reçu pour l'instant » | Aucun appui n'est encore arrivé au plugin. | Dans SimHub, les contrôles clavier sont désactivés par défaut : active-les dans « Controls and events » si tu veux utiliser une touche. |
| « Associe les boutons dans SimHub » | Le contrôle d'association n'est pas disponible dans la page. | Dans « Controls and events », associe ton bouton à l'action dont le nom est indiqué sur chaque ligne. |
| « Active l'appui long » | Avec l'option « un seul bouton », l'appui long ramène à l'écran maître. | Active l'appui long dans les réglages de la page. |
| « Appui long indisponible » | « L'appui long est indisponible avec cette version de SimHub : l'appui court agit à l'appui », ou SimHub n'a pas accepté les entrées appui et relâchement. | L'appui court continue d'agir ; vérifie la version de SimHub et signale-le. |
| « SimHub n'a pas tout accepté » | Par exemple : « SimHub a refusé d'enregistrer les actions : les boutons ne peuvent pas être associés. Le détail est dans le journal. » | Relance SimHub ; si ça continue, joins le journal à ton signalement. |
| « Réglages non enregistrés » | Les réglages de la page n'ont pas pu être écrits. | Libère de la place ou vérifie les droits du dossier de données, puis réessaie. |

Les boutons du volant, l'appui long et l'affichage de l'écran demandé sur le volant sont **à prouver en recette**. Les touches et boutons de SimHub dépendent de ta configuration : si un bouton n'apparaît pas dans la liste de SimHub, note la version de SimHub et signale-le.

## Le Studio <a id="depannage-studio"></a>

### Enregistrement impossible <a id="depannage-studio-enregistrement"></a>

Le Studio garde toujours tes modifications quand l'enregistrement échoue :

- « Le disque est plein : rien n'a été enregistré. Libère de la place puis réessaie ; tes modifications sont gardées. »
- « Accès refusé au dossier de données : rien n'a été enregistré. Tes modifications sont gardées. »
- « Erreur de disque : rien n'a été enregistré. Tes modifications sont gardées, réessaie. »
- « Le profil est en lecture seule : rien n'a été enregistré. » (profil venant d'une version plus récente du plugin : mets le plugin à jour)
- « Ce profil de voiture n'existe plus : rien n'a été enregistré. »

Clique sur **Réessayer** après avoir corrigé la cause.

### Import ou image refusés <a id="depannage-studio-import"></a>

- **Fichier de profils** : « Ce fichier n'est pas un fichier de profils Ambitious », « Ce fichier est endommagé », « ne peut pas être lu », « vient d'une version plus récente » (mets le plugin à jour). Dans ces cas rien n'est importé.
- **Import interrompu** : le message donne le fichier de sauvegarde à importer pour revenir en arrière.
- **Image** : seuls les fichiers PNG ou JPEG de 10 Mo au maximum et de 4096 pixels au maximum de chaque côté sont acceptés. Un fichier introuvable, illisible ou abîmé est refusé et rien n'est ajouté.

### Une alerte ne s'affiche pas, ou est coupée <a id="depannage-alertes"></a>

- Vérifie son interrupteur dans Studio, onglet **Alertes**.
- Une seule alerte s'affiche à la fois, les drapeaux avant les réglages ; rien ne s'affiche sur les écrans de veille et contact coupé, ni sans jeu.
- Une ligne plus large que son cadre est coupée : réduis la taille du texte.
- Une alerte qui dure (carburant bas, batterie faible) masque le bilan du tour.

### Mon volant est « Non connecté » ou « Écran non associé » <a id="depannage-volant"></a>

- Vérifie dans « Devices » de SimHub que SimHub voit l'écran du volant.
- Refais l'association quand le plugin la propose (« Associer »).
- L'état de connexion en direct n'a pas été prouvé sur plusieurs volants : signale-le s'il est faux.

## Les mises à jour <a id="depannage-maj"></a>

### Messages d'erreur <a id="depannage-maj-erreurs"></a>

| Message | Piste |
|---|---|
| « Pas de connexion. Vérifie ton réseau, puis réessaie. » | Rétablis la connexion, puis clique sur **Réessayer**. Le reste de SimHub reste utilisable. |
| « GitHub limite le nombre de requêtes. Réessaie dans quelques minutes. » | Attends quelques minutes. |
| « Le serveur met trop de temps à répondre. » ou « Le serveur a un problème. » | Réessaie plus tard. |
| « Aucune version publiée n'a été trouvée. » | Rien n'est publié sur le canal choisi. Réessaie plus tard, ou télécharge la dernière version sur la page des versions. |
| « Cette version est plus ancienne que celle que tu as déjà ou que tu as déjà vue. La mise à jour est refusée. » | Protection volontaire : le plugin ne revient pas en arrière tout seul. |
| « Fichier refusé : il ne correspond pas à la somme de contrôle ou à la taille publiées… » | Le fichier est supprimé et rien n'est installé. Réessaie ; si ça se répète, signale-le. |
| « Les informations de mise à jour sont abîmées » ou « Mise à jour non comprise : ce plugin ne connaît pas ce format » | Rien n'est modifié. Une version plus récente du plugin est peut-être nécessaire. |
| « Le dossier des mises à jour n'est pas accessible en écriture… » | Libère de l'espace ou vérifie les droits de ton dossier. |
| « SimHub trop ancien » | « Mets SimHub à jour, puis vérifie à nouveau. » |
| « Ce dossier demande les droits d'administrateur. » | Voir [Droits d'administrateur](06-mises-a-jour.md#mises-a-jour-admin). |
| « L'assistant de mise à jour est introuvable dans le dossier du plugin » | Rien n'est modifié. Les fichiers du plugin sont incomplets : réinstalle le plugin avec l'installeur publié, ou en recopiant les trois fichiers de la version (voir [Installation](02-installation.md#installation-manuelle)). |
| « Un incident inattendu est survenu. Rien n'a été modifié. » | Joins le journal à ton signalement (voir [Journal](#depannage-journal)). |
| Bandeau « Source locale de test » | Les mises à jour viennent d'un dossier de test de ce PC, pas de GitHub. Ce bandeau n'apparaît pas en usage normal. |

### Mise à jour interrompue <a id="depannage-maj-interrompue"></a>

Si le badge dit « Reprise nécessaire » ou « Échec, version précédente restaurée », ou si la page parle d'une mise à jour interrompue, suis les indications de [Si le démarrage de la nouvelle version échoue](06-mises-a-jour.md#mises-a-jour-echec). Le bouton **Ouvrir le dossier des copies** montre les copies de secours.

## Journal <a id="depannage-journal"></a>

Le journal du plugin est écrit dans le dossier de données, sous `logs\`. Joins-le à ton signalement quand on te demande des détails.

## Signaler un problème <a id="depannage-signaler"></a>

Le code du plugin n'est pas public : le moyen de signaler un problème est un **ticket** sur le dépôt public, à l'adresse [github.com/Ambitious-dashboard/ambitious-dashboard/issues](https://github.com/Ambitious-dashboard/ambitious-dashboard/issues). Il n'est pas possible d'y proposer du code.

Dans ton ticket, donne :

- la version du plugin (en haut à droite de la fenêtre) et celle de SimHub ;
- ce que tu faisais, ce que tu attendais et ce qui s'est passé ;
- le texte exact du message affiché ;
- si utile, le journal du plugin.

**Ne mets aucune information sensible dans un ticket public** (nom de compte Windows, chemin personnel, identifiant). Aucune adresse e-mail de contact n'est proposée à ce jour.
