# Les pages du plugin <a id="pages"></a>

Ce chapitre décrit les pages une par une, dans l'ordre des onglets.
Les pas à pas du Studio sont dans [Personnalisation](05-personnalisation.md#personnalisation).

## Le cadre commun <a id="pages-cadre"></a>

Toutes les pages partagent le même cadre : un en-tête, une barre d'onglets et, parfois, un bandeau.

### L'en-tête <a id="cadre-entete"></a>

L'en-tête montre le logo, le nom « Ambitious Dashboard » et le numéro de version.

### La barre d'onglets <a id="cadre-onglets"></a>

Les onglets sont : Studio, Commandes, Voitures, Réglages. Un onglet « Assistant » s'ajoute en tête tant qu'une étape du premier démarrage manque.
Le plugin s'ouvre sur le Studio. Quand la fenêtre est étroite, deux flèches font défiler les onglets.

| Touche | Effet |
|---|---|
| Tab, Maj+Tab | Passent à l'élément suivant, au précédent |
| Flèche gauche, flèche droite | Passent d'un onglet à l'autre quand la barre d'onglets a le focus |

Aucun raccourci n'est prévu pour changer de page.

### Les bandeaux <a id="cadre-bandeaux"></a>

| Bandeau | Quand | Bouton |
|---|---|---|
| « Impossible d'écrire dans le dossier de SimHub » | Windows refuse l'écriture | « Voir comment faire » ; le message demande de relancer SimHub en administrateur |
| « Le plugin a rencontré un problème » | Une erreur est survenue | Aucun : relance SimHub |
| « L'interface n'a pas pu s'afficher » | L'interface a échoué à s'afficher. Un détail pour le support est donné | Aucun |

### Les captures de ce manuel <a id="cadre-captures"></a>

- Les captures de la version 0.5.0 sont prises dans SimHub, sans jeu lancé, sauf celle de l'assistant, prise hors SimHub avec des données d'exemple.
- Les images du dashboard sont des aperçus dessinés par le Studio, avec des valeurs d'exemple. Ce ne sont pas des rendus du volant.

## Assistant <a id="page-assistant"></a>

### À quoi sert cette page <a id="assistant-role"></a>

L'assistant te guide au premier démarrage.
Il s'ouvre dans une fenêtre par-dessus le plugin, que tu peux fermer (croix ou Échap). L'onglet reste tant qu'une étape manque, puis disparaît.
Il revient si NeoRed manque, ou si le dashboard est absent, ancien ou abîmé.

### Ce que tu vois <a id="assistant-voir"></a>

![Capture d'écran de l'assistant, étape 1 : vérification des dépendances](../img/assistant-ok-fr.png)

*Assistant, étape 1 : capture de la version 0.5.0 prise hors SimHub, avec des données d'exemple.*

| Étape | Contenu |
|---|---|
| 1. Dépendances | Le Mans Ultimate, SimHub, le plugin et NeoRed LMU Data |
| 2. Écran du volant | La résolution de l'écran, un nom facultatif, plusieurs volants possibles |
| 3. Look | Le look du dashboard (disposition, style des alertes) ; le dashboard s'installe avec ces choix |
| 4. Pilote | Le nom (40 caractères) et le numéro (4 caractères) du pilote, avec un aperçu de l'écran Veille. Après l'import d'un profil, les champs sont déjà remplis |
| 5. Fin | L'accès au Studio |

Les formats proposés à l'étape 2 sont 800×480, 854×480, 1024×600, 1280×400, 480×480 (carré ou rond) et « Autre écran ».
Si plusieurs écrans de SimHub peuvent correspondre à un volant, le plugin demande « Quel écran est celui de ce volant ? » (« Associer » ou « Plus tard »).

### Les boutons <a id="assistant-boutons"></a>

| Bouton | Ce qu'il fait |
|---|---|
| « Installer » ou « Mettre à jour » | Met NeoRed ou le dashboard en place, après confirmation |
| « + Ajouter un volant » | Garde le volant saisi et permet d'en saisir un autre |
| « Retirer » | Retire un volant saisi |
| « Retour », « Continuer », « Terminer » | Passe d'une étape à l'autre |
| « Ouvrir le Studio » | Ouvre le Studio |

### Les états <a id="assistant-etats"></a>

| Situation | Ce que fait l'assistant |
|---|---|
| NeoRed absent | « Continuer » reste grisé tant qu'il n'est pas installé |
| NeoRed ancien | La mise à jour est proposée, elle est facultative |
| Jeu non détecté | « Lancez le jeu pour le détecter » ; cela ne bloque pas |

## Studio <a id="page-studio"></a>

### À quoi sert cette page <a id="studio-role"></a>

Le Studio règle le dashboard : disposition, thème, alertes, et gère tes profils.
Un aperçu dessiné montre l'écran que tu règles, à la résolution du volant choisi et avec la version du dashboard.

### Ce que tu vois <a id="studio-voir"></a>

![Capture d’écran du Studio, onglet Affichage : disposition et zone choisie](../img/studio-dashboard-fr.png)

*Studio, onglet Affichage : capture dans SimHub (0.5.0), sans jeu lancé. L'aperçu est dessiné par le Studio avec des valeurs d'exemple, ce n'est pas un rendu du volant.*

| Zone | Contenu |
|---|---|
| Au-dessus de l'aperçu | Le menu « Volant » (choisir ou ajouter un volant) et le menu « Écran » (Écrans, Drapeaux, Alertes, Autres) |
| À gauche | L'aperçu. Un clic sur une zone ou un élément ouvre ses réglages à droite |
| À droite | Quatre onglets : « Affichage », « Thèmes », « Alertes », « Profils ». Le nom, le numéro et le logo se changent d'un clic dans l'aperçu |
| Barre d'actions | « Défaire », « Refaire », « Tout rétablir… », « Annuler », « Enregistrer » |

### Les onglets du Studio <a id="studio-boutons"></a>

| Onglet | Ce qu'on y règle |
|---|---|
| Affichage | La disposition, le widget de chaque zone (dont le style du bloc central), l'apparence des zones, la barre du haut, les éléments un par un |
| Thèmes | Le thème général et la palette de l'écran |
| Alertes | L'emplacement des alertes, leur activation, leur couleur, leur texte et sa taille, la durée d'affichage, l'alerte de test |
| Profils | « Mes volants » (ajouter, renommer, supprimer un volant) et leurs profils : créer, renommer, dupliquer, supprimer, exporter, importer, copier |

### Les états <a id="studio-etats"></a>

| État | Ce que ça veut dire |
|---|---|
| « Profil d'origine : rien n'a encore été changé. » | Premier lancement |
| « Des modifications non enregistrées ont été retrouvées » | « Reprendre » les garde, « Abandonner » les jette |
| « Modifications non enregistrées » | Tu as changé quelque chose sans enregistrer |
| « Tout est enregistré » | Il n'y a rien à enregistrer |
| Lecture seule | Le profil vient d'une version plus récente : tu peux le regarder, pas le modifier |
| « Non disponible sur le volant » | Le réglage est grisé : il n'agit pas sur le volant |
| « Valeur indisponible : l'aperçu affiche « — » » | La voiture n'a pas la donnée |

### À prouver en recette <a id="studio-recette"></a>

- La fidélité de l'aperçu par rapport au dashboard réel.
- L'effet des réglages sur les cinq résolutions autres que 854×480.
- Deux volants de résolutions différentes, et l'état « Connecté » d'un volant.

## Commandes <a id="page-buttons"></a>

### À quoi sert cette page <a id="buttons-role"></a>

La page Commandes dit quel bouton de ton volant fait quoi.
Un menu à gauche propose deux entrées : « Actions » et « Touches virtuelles ».

### Ce que tu vois <a id="buttons-voir"></a>

![Capture d’écran de la page Commandes (onglet Actions)](../img/buttons-ok-fr.png)

*Commandes : capture dans SimHub (0.5.1), onglet Actions.*

« Actions » est une liste plate, comme les contrôles de SimHub : le nom de l'action à gauche, la cellule « Button in SimHub » propre à SimHub à droite (« Click to configure », ou le bouton une fois associé). Les groupes, dans l'ordre :

| Groupe | Contenu |
|---|---|
| « Écrans » | Course (avec le badge « Affiché » tant qu'elle est sur le volant) et Relatif |
| « Navigation entre écrans » | « Écran de dash suivant », « Écran de dash précédent », « Retour à l'écran maître », « Fermer l'alerte affichée », puis le réglage « Écran maître » |
| « Ambitious Menu » | « Ouvrir ou fermer le menu », puis une ligne par page du menu : Session, Carburant, Pneus, Électronique, Pitstop, Dash |
| « Navigation du menu » | Haut, bas, gauche, droite, valider, retour. Un bouton par ligne pilote le menu affiché sur le dashboard (voir [Le menu du volant](05-personnalisation.md#studio-menu)) |

Le type d'appui (court, long, maintenu…) se choisit dans le sélecteur de SimHub quand tu cliques sur « Click to configure » : la page n'a plus de colonne d'appui court ou long. « Touches virtuelles » indique seulement que la fonction est prévue dans une prochaine version.

Un bouton associé à Course, à Relatif, à « Écran de dash suivant », à « Écran de dash précédent » ou à « Retour à l'écran maître » change l'écran affiché par le dashboard sur le volant. Au démarrage, Course est affiché. Un écran désactivé dans le Studio n'est jamais affiché : la page le dit dans son message d'état. Une ligne « Page du menu » ouvre directement le menu sur cette page.

### Associer un bouton <a id="buttons-associer"></a>

1. Dans la liste « Actions », clique sur « Click to configure » de la ligne voulue.
2. Dans le sélecteur de SimHub, appuie sur le bouton de ton volant et choisis le type d'appui.
3. Pour une touche du clavier, active d'abord les contrôles clavier : ils sont désactivés par défaut dans SimHub.
4. Appuie sur le bouton : le badge « Affiché » suit l'écran montré par le volant.
5. Si SimHub ne voit pas ton volant, branche-le, puis vérifie-le dans « Devices ».

Le bouton « Comment faire » du bandeau ouvre cette aide dans le plugin.

### Les réglages <a id="buttons-boutons"></a>

| Réglage | Ce qu'il fait |
|---|---|
| « Écran maître » | Choisit l'écran atteint par « Retour à l'écran maître » |

Le délai de l'appui long et l'option « un seul bouton qui fait défiler les écrans » ne sont plus sur la page. Si tu les avais réglés avec une version précédente, le plugin les garde et les applique toujours aux entrées « Btn_* » que tu avais associées ; pour obtenir un appui long maintenant, choisis « Long press » dans le sélecteur de SimHub.

### Les états <a id="buttons-etats"></a>

| Message | Ce que ça veut dire |
|---|---|
| « Aucun appui de bouton reçu pour l'instant » | Rien n'est encore associé, ou le bouton n'a pas été pressé |
| « SimHub n'a pas tout accepté » | SimHub a refusé d'enregistrer des actions ou des entrées. Le détail est dans le journal |
| « Réglages non enregistrés » | Disque plein, accès refusé ou erreur |
| « Initialisation impossible » | Cette partie du plugin n'a pas pu démarrer |

### À prouver en recette <a id="buttons-recette"></a>

- Les types d'appui choisis dans le sélecteur de SimHub (court, long) sur un vrai volant.
- Les lignes « Page du menu » à l'affichage du volant.
- Le changement d'écran à l'affichage du volant (R-0.5.1-L01-D01 à D08) : avant le lot 0.5.1-L01, il n'avait jamais été prouvé.

## Voitures <a id="page-vehicle"></a>

### À quoi sert cette page <a id="vehicle-role"></a>

La page Voitures associe les voitures aux profils avec des règles.
Les profils eux-mêmes se créent et se règlent dans le [Studio](#page-studio).

### Ce que tu vois <a id="vehicle-voir"></a>

![Capture d’écran de l’onglet Voitures : les profils et les règles](../img/vehicle-ok-fr.png)

*Voitures : capture dans SimHub (0.5.0), sans jeu lancé. Le catalogue ne connaît ici qu'une voiture.*

| Zone | Contenu |
|---|---|
| « Profils » | La liste des profils. « Actif » marque le profil appliqué |
| « Règles » | Le tableau : numéro, « Motif », « Correspond à », « Profil » |
| « Testeur de règle » | Un champ pour tester un nom de voiture |

### Les règles <a id="vehicle-regles"></a>

Une règle dit : « si la voiture correspond à ce motif, utilise ce profil ».

- Le motif porte sur le nom de la voiture, sa classe ou son identifiant.
- Jokers : `*` remplace plusieurs caractères, `?` en remplace un.
- La règle la plus haute gagne.
- Une voiture qu'aucune règle ne reconnaît utilise le profil par défaut.
- Cinq règles de classe sont livrées, avec les noms de classe envoyés par le jeu : LMP3, LMP2, Hypercar, GT3 (profil LMGT3) et Innovative (profil Nascar).

### Les boutons <a id="vehicle-boutons"></a>

| Bouton | Ce qu'il fait |
|---|---|
| « Ajouter une règle » | Ouvre le formulaire : « Champ », « Motif », « Profil ». La règle est ajoutée en haut |
| Flèches d'une règle | Monte ou descend la règle |
| Crayon, corbeille | Modifie ou supprime la règle |
| « Importer des règles » | Remplace tes règles par celles d'un fichier, après confirmation et copie de sécurité |
| « Exporter les règles » | Écrit tes règles dans un fichier `.ambitious-rules.json` |
| « Remettre les règles d'origine » | Remplace tes règles par celles d'origine, après confirmation |

### Les états <a id="vehicle-etats"></a>

| État | Ce que ça veut dire |
|---|---|
| « Aucune règle » | Toutes les voitures utilisent le profil par défaut |
| « Masquée par la règle n : elle ne gagnera jamais » | Une règle plus haute la couvre |
| « Modifications désactivées » | Les profils viennent d'une version plus récente : lecture seule |

### À prouver en recette <a id="vehicle-recette"></a>

- Les noms de classe envoyés par le jeu pour LMP2, LMP3, LMGT3 et Nascar.
- Le changement de profil en changeant de voiture, pour ces classes.

## Installation <a id="page-install"></a>

### À quoi sert cette page <a id="install-role"></a>

La section Installation de Réglages installe le dashboard dans SimHub.
Elle vérifie aussi ce dont il dépend : SimHub, NeoRed LMU Data Plugin et le plugin mémoire partagée de LMU. Chaque élément a sa carte ; le bouton de l'action à faire est plein, les autres sont en contour.

### Ce que tu vois <a id="install-voir"></a>

![Capture d’écran de la page Installation des Réglages : dashboard installé et conforme](../img/settings-ok-fr.png)

*Installation : capture dans SimHub (0.5.0), dashboard installé et conforme.*

| Carte | Contenu |
|---|---|
| « Ambitious Dashboard » | La version, l'état, l'« Emplacement » (`DashTemplates\Ambitious Dashboard 0.5.0 854x480` par exemple) et « Fichiers vérifiés » |
| « NeoRed LMU Data Plugin » | Absent, Présent, Version insuffisante ou Inconnu ; auteur Haagel et page officielle |
| « Plugin mémoire partagée » | Absent, Présent ou Désactivé, avec « Installer » ou « Activer » (confirmation, jeu fermé) |
| « Roboto Condensed » | La police du dashboard : « Présent » ou « Absent », avec « Installer » quand elle manque. Le plugin l'installe aussi seul à son démarrage, pour ton compte Windows, sans droits d'administrateur |
| « SimHub » | Compatible ou À vérifier, version détectée, dossier `DashTemplates`, droit d'écriture |

### Les boutons <a id="install-boutons"></a>

| Bouton | Quand | Ce qu'il fait |
|---|---|---|
| « Installer » | Dashboard non installé | Demande une confirmation, puis copie le dashboard. Rien n'est supprimé ni écrasé |
| « Mettre à jour » | Version obsolète | Installe la nouvelle version à côté |
| « Réparer » | Dashboard installé | Remet les fichiers d'origine ; ta version actuelle est d'abord copiée dans les sauvegardes |
| « Garder ma version » | Dashboard modifié | Garde ta version retouchée |
| « Archiver les anciennes versions » | Anciennes versions présentes | Les copie dans les sauvegardes, puis les retire de `DashTemplates` |
| « Désinstaller » | Dashboard installé | Copie chaque dossier « Ambitious Dashboard » dans les sauvegardes, puis le retire |
| « Affecter à l'appareil » | Dashboard conforme | Affiche l'aide en 4 étapes |
| « Ouvrir le dossier » | Selon l'état | Ouvre le dossier concerné |
| « Vérifier » | Carte de dépendance, ou état non vérifié | Relit l'état |

Le plugin ne télécharge jamais NeoRed. L'installeur inclut la version fournie.

### Affecter le dashboard à l'appareil <a id="install-affecter"></a>

Le plugin ne peut pas affecter le dashboard à ta place. Il affiche une aide en 4 étapes, à faire dans l'écran « Devices » de SimHub.
Elles sont reprises dans [Première configuration](03-premiere-configuration.md#config-affecter).

### Les états <a id="install-etats"></a>

| Étiquette du dashboard | Ce que ça veut dire |
|---|---|
| « Non installé » | Le dashboard n'est pas encore dans SimHub |
| « Conforme » | Identique à la version du plugin |
| « Obsolète » | Une version plus ancienne est installée |
| « Modifié » | Tu l'as retouché dans Dash Studio |
| « Corrompu » | Des fichiers manquent ou sont illisibles |
| « Non vérifié » | L'état n'a pas pu être lu |
| « Archive invalide » | Le dashboard fourni avec le plugin est abîmé : réinstalle le plugin |

### À prouver en recette <a id="install-recette"></a>

- L'installation et la réparation avec les nouveaux dashboards, aux six résolutions.
- La désinstallation complète.

## Mises à jour <a id="page-updates"></a>

### À quoi sert cette page <a id="updates-role"></a>

La section Mises à jour de Réglages vérifie si une nouvelle version existe, puis l'installe si tu le décides.
Le détail est dans [Mises à jour](06-mises-a-jour.md#mises-a-jour).

### Ce que tu vois <a id="updates-voir"></a>

![Capture d’écran de la page Mises à jour des Réglages : version installée et réglages](../img/updates-ok-fr.png)

*Mises à jour : capture dans SimHub (0.5.0) faite avant la publication ; la page indique donc que la version installée est plus récente que la dernière version publique.*

| Zone | Contenu |
|---|---|
| « Version installée » | La version, la dernière vérification, « Vérifier maintenant » |
| « Version précédente » | « Retour à la version précédente », quand une sauvegarde existe |
| État de la recherche | « À jour », la version proposée avec ses notes, ou « Version installée plus récente » |
| « Réglages des mises à jour » | Le canal « Stable » ou « Bêta » et « Vérifier à l'ouverture du plugin » |

### Les boutons <a id="updates-boutons"></a>

| Bouton | Ce qu'il fait |
|---|---|
| « Vérifier maintenant » | Cherche une nouvelle version tout de suite |
| « Télécharger la mise à jour » | Télécharge les fichiers et vérifie leur somme de contrôle |
| « Fermer SimHub et installer » | Demande une confirmation, ferme SimHub, remplace les fichiers et relance SimHub |
| « Autoriser et installer » | Quand le dossier demande les droits d'administrateur |
| « Installer le dashboard » | Installe le dashboard de la version |
| « Retour à la version précédente » | Remet la version précédente, gardée sur ce PC |

### Le déroulement d'une mise à jour <a id="updates-deroulement"></a>

Voir [Installer une mise à jour](06-mises-a-jour.md#mises-a-jour-installer).

### Les états <a id="updates-etats"></a>

| Étiquette | Ce que ça veut dire |
|---|---|
| « Pas encore vérifié » | Utilise « Vérifier maintenant » |
| « À jour » | Tu as la dernière version du canal choisi |
| « Mise à jour disponible » | Rien n'est téléchargé tant que tu n'as pas accepté |
| « Prête à installer » | Les fichiers sont vérifiés ; rien n'est installé avant ta confirmation |
| « Reprise nécessaire » | Une mise à jour précédente est inachevée |
| « Hors ligne », « Erreur » | Rien n'a été modifié |

## Réglages <a id="page-settings"></a>

### À quoi sert cette page <a id="settings-etat"></a>

La page Réglages regroupe les sections à gauche, leur contenu à droite.

| Section | Contenu |
|---|---|
| Installation | Voir [Installation](#page-install) |
| Mises à jour | Voir [Mises à jour](#page-updates), avec une section « À propos » et les crédits |
| À propos | Versions, liens, signaler un bug ou une suggestion, soutien |
| Reset | Remettre Ambitious Dashboard à l'état d'usine |
| Langues | La langue suit celle de SimHub : français de France en français, toutes les autres en anglais. Lecture seule |

### À propos et signaler un bug ou une suggestion <a id="settings-apropos"></a>

La section « À propos » de Réglages affiche la version d'Ambitious Dashboard, celle de SimHub et de Windows, le jeu et la classe de voiture détectés, des liens (page du projet, notes de version) et les crédits.

Pour signaler un bug ou proposer une idée :

1. Clique sur « Signaler un bug ou une suggestion ».
2. Ton navigateur s'ouvre sur la page « nouvelle anomalie » du dépôt public. Le texte est déjà rempli avec la version du plugin, celle de SimHub et de Windows, le jeu et la classe de voiture détectés.
3. Garde « Bug » ou « Suggestion » sur la première ligne, écris un titre, réponds aux deux questions, puis valide la page.

Le texte prérempli ne contient ni journal, ni nom de session, ni nom de profil, ni chemin de dossier. Le plugin n'envoie rien tout seul et ne contient ni clé ni compte : tu envoies toi-même l'anomalie depuis GitHub (un compte GitHub est nécessaire pour cela).

### Réinitialiser Ambitious Dashboard <a id="settings-reset"></a>

La section « Reset » de Réglages remet Ambitious Dashboard à l'état d'usine, comme au premier lancement.

**Ce qui est effacé** : tes profils et le brouillon, les réglages (boutons, alertes, langue choisie à la main), les profils de volant, les images, l'état de l'installation et de l'assistant, et les dashboards Ambitious Dashboard dans SimHub (ils sont réinstallés depuis le plugin, sans téléchargement).

**Ce qui n'est pas touché** : SimHub et ses autres dashboards, les autres plugins et leurs données, NeoRed, les fichiers du plugin et les journaux.

Avant de commencer, sauvegarde si tu veux garder tes réglages : Studio, Profiles, Export, ou copie le dossier de données (le bouton « Ouvrir le dossier de données » l'ouvre). Une sauvegarde automatique est aussi faite avant tout effacement, dans `%LocalAppData%\AmbitiousDashboard-reset-backup\<date>\`. Seule la dernière est gardée.

1. Clique sur « Réinitialiser… », lis la fenêtre et coche la case de confirmation.
2. Clique sur « Réinitialiser et fermer SimHub ». SimHub se ferme (AmbitiousUpdater le force à quitter s'il ne se ferme pas), puis AmbitiousUpdater sauvegarde, efface, cherche une nouvelle version et relance SimHub (environ une minute).
3. Si une nouvelle version existe, choisis « Installer » ou « Continuer avec la version actuelle ».
4. Au redémarrage, l'assistant du premier lancement affiche le résultat et l'emplacement de la sauvegarde.

« Annuler » ne change rien. Si un fichier est utilisé par un autre programme, la fenêtre l'indique et propose « Réessayer ».

### Le mode développeur <a id="settings-developpeur"></a>

Neuf clics rapides sur le numéro de version, puis une confirmation, ajoutent des outils d'essai en bas de la page « Mises à jour », jusqu'à la fermeture du plugin. Tu n'en as pas besoin pour utiliser le dashboard.

### Où est la langue <a id="settings-langue"></a>

Ouvre Réglages, section Langues. Voir aussi [Première configuration](03-premiere-configuration.md#config-langue).
