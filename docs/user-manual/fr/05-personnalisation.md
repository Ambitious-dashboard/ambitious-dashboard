# Personnaliser le dashboard avec le Studio <a id="personnalisation"></a>

Ce chapitre explique, pas à pas, comment changer l'apparence et le contenu du dashboard depuis l'onglet **Studio** du plugin : textes, tailles, sources des valeurs, couleurs, thèmes, fonds d'écran, écrans actifs, import et export.

Le Studio est écrit d'après le plugin tel qu'il existe, mais il n'a pas encore été essayé dans SimHub par la recette finale. Chaque fonction décrite ici est donc **à prouver en recette** ; le tableau de [Fonctions et statuts](91-fonctions-statuts.md#fonctions-statuts) donne la liste des lignes de recette qui s'y rattachent. Les mots techniques sont expliqués dans le [glossaire](90-glossaire.md#glossaire).

## Avant de commencer <a id="personnalisation-avant"></a>

- Le Studio règle le dashboard Ambitious **installé** (voir [Installation](02-installation.md#installation)). Sans dashboard installé, il n'y a rien à régler en jeu.
- Tes réglages sont enregistrés dans le dossier de données du plugin, `%LocalAppData%\AmbitiousDashboard\`, pas dans le dossier de SimHub. Avant ta première séance de réglages, copie ce dossier (SimHub fermé) dans un endroit de ton choix : c'est ta sauvegarde.
- L'aperçu du Studio est un **aperçu dessiné** d'après le dashboard, avec des valeurs d'exemple. Ce n'est pas une capture du volant : le rendu réel dans SimHub est à prouver en recette.

## Ouvrir le Studio <a id="studio-ouvrir"></a>

1. Ouvre le plugin Ambitious Dashboard dans SimHub.
2. Clique sur l'onglet **Studio**.
3. Au premier lancement, un bandeau dit « Premier lancement : Profil d'origine : rien n'a encore été changé. »

La page est coupée en deux. À gauche : l'aperçu de l'écran choisi et la carte « Écran et images ». À droite : le choix de l'écran et deux onglets, **Palette de rôles** et **Élément sélectionné**.

![Capture d'écran de la page Studio : aperçu dessiné de l'écran Course et réglage d'un élément](../img/studio-selected-fr.png)

*Capture d'écran de la page Studio, prise sur un banc d'essai hors SimHub avec des données d'exemple. L'aperçu dessiné n'est pas une capture du volant.*

## Choisir ce que tu règles <a id="studio-cible"></a>

En haut à gauche, la liste **Je règle** propose :

- **Tous les véhicules** : le profil global, qui s'applique à toutes les voitures ;
- un **profil de voiture** (par exemple « Hypercar »), noté « (réglages propres) » quand il en a. Le profil de voiture ne garde que les réglages que tu changes pour lui ; tout le reste suit le profil global.

Quand tu règles un profil de voiture, le Studio le rappelle : « seuls les réglages que tu changes ici s'appliquent à cette voiture, le reste suit le profil global ». Un réglage qui vient du profil global ne peut pas être défait depuis un profil de voiture : il faut repasser sur « Tous les véhicules ».

Si tu changes de cible avec des modifications non enregistrées, le Studio demande : « Les enregistrer avant de changer de cible ? ». Tu peux enregistrer, abandonner les modifications ou rester ici.

Les profils de voiture et les règles qui les associent aux voitures sont gérés dans la page Véhicule (voir [Véhicule](04-pages.md#page-vehicle)).

## Choisir l'écran <a id="studio-ecran"></a>

À droite, sous « Écran », la liste déroulante et les flèches précédent et suivant changent l'écran affiché dans l'aperçu : Course, Relatif, Veille, Bilan du tour, drapeaux, alertes, etc. La liste complète est donnée plus bas, dans [Les écrans du dashboard](#personnalisation-ecrans).

## Régler un élément <a id="studio-element"></a>

1. Dans l'aperçu, clique sur l'élément à changer : il s'entoure d'un cadre. Clique-le encore pour le désélectionner. Tu peux aussi le chercher par son nom avec « Chercher un élément » (onglet **Élément sélectionné**, sans élément choisi).
2. Le chemin de l'élément s'affiche (par exemple « Course > Tuile > Antipatinage »), avec un badge **Origine** (rien changé) ou **Modifié**.
3. Règle ce que le Studio propose pour cet élément (voir ci-dessous).
4. Le bouton « Rétablir cet élément » remet l'élément d'origine ; « Revenir à la liste » ferme sa fiche.

Les réglages proposés dépendent du type d'élément : libellé, tuile, encadré, valeur. Ils ne sont pas les mêmes partout.

### Titre, texte et taille <a id="studio-element-texte"></a>

- **Texte** (libellé) : au plus 40 caractères.
- **Titre** (tuile) : au plus 16 caractères.
- **Taille du texte** : boutons « − » et « + », de 60 % à 130 %.

Si un champ est refusé, le Studio l'explique : « Ce champ est obligatoire », « Au maximum 40 caractères », « Saisis un nombre entre … et … ». (limites attendues, à prouver en recette)

### Source de la valeur <a id="studio-element-source"></a>

Une tuile ou une valeur affiche une donnée choisie dans une liste. Pour la changer :

1. Ouvre la liste « Source de la valeur ».
2. Choisis une source parmi celles qui sont **compatibles** avec cette valeur : la liste annonce leur nombre (« n sources compatibles avec cette valeur »). La source en cours est marquée « Actuelle ».
3. Les sources sont rangées par familles : batterie, carburant et énergie, chronos, classement, écart au meilleur tour, freins, horloge, météo, numéro de tour, pédales, pneus, réglages de la voiture, temps de session, tour estimé.
4. Une source marquée « À confirmer en jeu » n'a pas encore été vérifiée en course.

Si la voiture n'a pas la donnée choisie (par exemple pas de batterie sur une voiture sans hybride), l'aperçu et le dashboard doivent afficher « — » et non « 0 » : « Valeur indisponible : l'aperçu affiche « — » ». (à prouver en recette)

### Couleur <a id="studio-element-couleur"></a>

1. Clique sur la pastille de couleur de l'élément.
2. Écris la couleur en `#RRGGBB` (6 chiffres), ou en `#AARRGGBB` (8 chiffres) pour une couleur translucide. Exemple donné par le Studio : `#0F9ED8`.
3. Clique sur **Appliquer**, ou sur **Fermer** pour renoncer.
4. « Revenir au rôle » rend à l'élément la couleur de son rôle (voir [Palette de rôles](#studio-roles)).

Une couleur ne contient que les chiffres 0 à 9 et les lettres A à F. Un badge « Suit : » suivi du nom du rôle indique que la couleur de l'élément suit celle de son rôle ; « Personnalisée » indique qu'elle a été changée pour cet élément seul.

### Éléments non réglables <a id="studio-element-fixes"></a>

Certains éléments portent la mention **« Non réglable (design fixe) »** : ils sont affichés mais leur fiche est en lecture seule (par exemple la vitesse, le rapport engagé, les secteurs, les LED). Le dashboard ne prévoit pas de réglage pour eux dans cette version. Un élément sans couleur réglable répond : « Cet élément n'a pas de couleur réglable. »

### Nom et numéro du pilote <a id="studio-element-identite"></a>

1. Choisis l'écran **Veille**.
2. Clique sur le nom ou sur le numéro dans l'aperçu.
3. Écris le nom (40 caractères au plus) et choisis son affichage : nom complet, initiale et nom, nom seul ou 3 lettres. Le numéro tient en 4 caractères.
4. Clique sur **Enregistrer** pour envoyer tes changements au dashboard.

**Tout rétablir** et **Rétablir cet écran** gardent ton nom et ton numéro. **Rétablir cet élément** les remet à l'origine. À prouver en recette.

## Thèmes <a id="studio-themes"></a>

Un thème change d'un coup les couleurs de tout le dashboard. Quatre thèmes sont proposés : **Origine A5**, **Endurance nuit**, **Contraste élevé** et **Graphite**.

1. Ouvre l'onglet **Palette de rôles**.
2. Dans la zone « Thèmes », clique sur la carte du thème voulu. Le thème en cours porte la mention « Thème actuel » ; si tu as ensuite changé une couleur à la main, l'état devient « Personnalisé ».
3. Regarde l'aperçu : toutes les couleurs ont changé en une seule action.
4. Pour annuler, clique sur **Défaire** : les couleurs d'avant reviennent.

Les couleurs qui informent en course ne changent jamais avec un thème : drapeaux, alertes, pneus, freins, classes, écarts et batterie. Quelques couleurs écrites à l'intérieur de valeurs calculées ne suivent pas encore le thème. (à prouver en recette)

![Capture d'écran de la page Studio : thèmes et palette de rôles](../img/studio-palette-fr.png)

*Capture d'écran de la page Studio, prise sur un banc d'essai hors SimHub avec des données d'exemple : les quatre thèmes, puis la palette de rôles.*

## Palette de rôles <a id="studio-roles"></a>

Un **rôle** colore toute une famille d'éléments : tu changes la couleur du rôle et tous ses éléments la suivent. Pour un seul élément, passe à l'onglet « Élément sélectionné ».

| Rôle | Ce qu'il colore, d'après le Studio |
|---|---|
| Couleur principale | Les bandeaux de titre et le rapport engagé |
| Couleur secondaire (libellés) | Les libellés aux couleurs de l'équipe et les barres associées |
| Accent | Le contour des tuiles et des panneaux, et d'autres usages à définir |
| Fond des tuiles | Le fond des tuiles et des panneaux ; sous « Avancé », le fond sombre et le voile |
| Texte | Les textes et les valeurs principales |
| Texte secondaire | Les textes plus discrets : titres de zone et petits libellés |
| Détails et repères | Les segments éteints, les libellés atténués et les repères des écrans ; sous « Avancé », les fonds noirs, le surlignage de ligne et quelques textes d'écrans particuliers |

Pour changer la couleur d'un rôle :

1. Clique sur la pastille du rôle et écris la couleur (voir [Couleur](#studio-element-couleur)), puis **Appliquer**.
2. Clique sur **Voir les zones** pour entourer, sur l'aperçu, les endroits que ce rôle colore sur l'écran affiché ; **Masquer les zones** les cache. Le Studio compte ces zones et précise celles qui sont « prévues dans une version suivante ».
3. **Revenir à l'origine** remet la couleur d'origine du rôle ; le badge repasse de « Modifié » à « Origine ».
4. Le bouton **Avancé** montre les réglages supplémentaires (fond sombre, voile).

À savoir : à la date de ce manuel, le rôle « secondaire » colore surtout des repères d'alerte et le rôle « principal » colore peu d'éléments visibles sur Course et Relatif. Le nom de certains rôles et la liste de leurs zones sont encore à confirmer en recette ; si tu ne vois pas de changement sur un écran, essaie « Voir les zones » ou un autre écran.

## Écran et images <a id="studio-images"></a>

La carte **Écran et images** (sous l'aperçu) règle l'écran affiché et ses fonds.

### Retirer ou remettre un écran dans la rotation <a id="studio-ecran-rotation"></a>

1. Choisis l'écran dans la liste « Écran ».
2. Dans la carte, utilise l'interrupteur « Cet écran fait partie de la rotation ».
3. Un écran désactivé porte le badge « Écran désactivé » ; le bouton de la page Boutons qui lui correspond n'a plus d'effet (voir [Boutons](04-pages.md#page-buttons)).
4. **Rétablir cet écran** remet tous les réglages de cet écran.

Le Studio refuse de désactiver le **dernier écran principal** : « Il faut garder au moins un écran principal actif : celui-ci ne peut pas être désactivé. » Les écrans de sécurité ne peuvent pas non plus être désactivés. (à prouver en recette)

### Fond et logo <a id="studio-fonds"></a>

1. Dans la liste « Images », choisis la cible : « Fond de tous les écrans », « Fond de l'écran … » ou « Logo de la page de veille ».
2. Choisis **Origine** (le fond d'origine du dashboard) ou **Image**.
3. Avec **Image**, clique sur « Choisir une image » et sélectionne un fichier PNG ou JPEG (10 Mo au maximum, 4096 pixels au maximum de chaque côté).
4. Règle le **cadrage** (la partie de l'image gardée visible), l'**assombrissement** et le **flou**.
5. « Retirer l'image » revient au fond d'origine.

Le logo de la page de veille se règle aussi en cliquant dessus dans l'aperçu de l'écran Veille (à prouver en recette) :

1. Choisis l'écran « Veille », puis clique sur le logo : ses réglages s'ouvrent à droite.
2. « Choisir une image » remplace le logo.
3. La grille **Cadrage** place le logo dans son cadre. Il n'est jamais rogné : selon sa forme, seules les lignes ou seules les colonnes ont un effet.
4. « Revenir au logo d'origine » annule ton image et recentre le logo.

La taille du logo ne se règle pas dans cette version.

Le Studio refuse et explique : « Ce fichier n'est pas une image PNG ou JPEG », « Cette image est trop lourde (10 Mo au maximum) », « Cette image est trop grande (4096 pixels au maximum de chaque côté) », « Cette image est abîmée : elle ne peut pas être lue ». Dans tous ces cas rien n'est ajouté. Si une image a disparu du dossier d'images, le réglage d'origine est affiché en attendant. (à prouver en recette)

## Enregistrer, défaire, refaire <a id="studio-enregistrer"></a>

En bas de la colonne de droite se trouvent les boutons **Enregistrer**, **Abandonner**, **Défaire**, **Refaire** et **Tout rétablir**.

1. Tes changements ne sont pas appliqués au dashboard tant que tu n'as pas cliqué sur **Enregistrer** : avant, la page affiche « Pas encore enregistré ». Après, elle affiche « Tout est enregistré. »
2. **Défaire** et **Refaire** parcourent tes changements, jusqu'à 50 : la page indique « n modification(s) peuvent être défaites (50 au maximum) ».
3. Les raccourcis Ctrl+Z, Ctrl+Y et Ctrl+S sont prévus (à prouver en recette).
4. **Abandonner** jette les modifications non enregistrées ; **Tout rétablir** remet tout le profil d'origine.

Si l'enregistrement échoue, le Studio garde tes modifications et le dit : « Le disque est plein », « Accès refusé au dossier de données », « Erreur de disque » ; libère de la place ou vérifie les droits du dossier, puis clique sur « Réessayer ».

## Brouillon retrouvé et lecture seule <a id="studio-brouillon"></a>

- **Brouillon retrouvé** : si SimHub s'est fermé avec des modifications non enregistrées, le Studio propose à la réouverture de les reprendre (**Reprendre**) ou de les jeter (**Abandonner**). Si la copie de sécurité n'a pas pu être écrite, un bandeau te conseille d'enregistrer dès que possible.
- **Lecture seule** : si le profil vient d'une version plus récente du plugin, le Studio l'affiche en lecture seule (« tu peux le regarder, pas le modifier ») ; la saisie, l'enregistrement et l'import sont désactivés et rien n'est écrit. Mets le plugin à jour (voir [Mises à jour](06-mises-a-jour.md#mises-a-jour)).

Ces deux comportements sont à prouver en recette.

## Exporter et importer un profil <a id="studio-profil-fichier"></a>

Un profil est un fichier de réglages que tu peux garder ou partager.

**Exporter**

1. Clique sur **Exporter le profil**.
2. Choisis le dossier et le nom ; le nom proposé finit par `.ambitious-profile.json`. Si le fichier existe déjà, le Studio demande « Le remplacer ? ».
3. Le message « Profil exporté. » confirme l'export.

**Importer**

1. Choisis d'abord « Tous les véhicules » dans « Je règle » : l'import remplace le profil global.
2. Clique sur **Importer un profil** et choisis un fichier `.ambitious-profile.json`.
3. Si tout va bien : « Profil importé. Tu peux l'annuler. » Une seule action **Défaire** annule l'import entier.
4. Si le fichier pose problème, le Studio refuse sans rien changer : fichier invalide, illisible, trop ancien, profil en lecture seule, ou profil venant d'une version plus récente du plugin (« mets le plugin à jour pour l'importer »).
5. Les réglages non valides d'un fichier sont ignorés et comptés dans le message. Si une image du profil manque, le Studio la signale : les images ne semblent pas voyager dans le fichier, mais rester dans le dossier d'images de ton PC (à confirmer en recette). Pour partager un profil avec images, copie aussi les images.

L'export et l'import sont à prouver en recette.

## Les écrans du dashboard <a id="personnalisation-ecrans"></a>

Le dashboard compte 22 écrans, tous réglables dans le Studio.

- **Écrans de rotation** : Course et Relatif. Ce sont eux que les boutons du volant font défiler (voir [Boutons](04-pages.md#page-buttons)).
- **Autres écrans** : Veille, Bilan du tour, Limiteur de vitesse aux stands, Contact coupé.
- **Drapeaux** : bleu, à damier, neutralisation de la course, vert, rouge, jaune.
- **Alertes** : batterie faible, répartition de freinage changée, dégâts, moteur coupé, moteur calé, lever de pied, carburant bas, cartographie changée, antipatinage changé, coupure d'antipatinage changée.

Les écrans autres que Course et Relatif s'affichent d'eux-mêmes quand la situation survient (par exemple le bilan du tour après un tour). Le moment exact où chacun apparaît est à prouver en recette.

Aperçus dessinés dans le Studio (valeurs d'exemple) :

![Aperçu dessiné de l'écran Course dans le Studio, avec des valeurs d'exemple : pas une capture du volant](../img/dashboard-course-all.png)

*Aperçu dessiné dans le Studio, pas une capture du volant ; capture réelle attendue.*

![Aperçu dessiné de l'écran Relatif dans le Studio, avec des valeurs d'exemple : pas une capture du volant](../img/dashboard-relative-all.png)

*Aperçu dessiné dans le Studio, pas une capture du volant ; capture réelle attendue. Les noms de pilotes sont remplacés par des pastilles blanches.*

## Limites connues de l'aperçu <a id="personnalisation-limites"></a>

- L'aperçu est dessiné d'après le dashboard : il peut différer du rendu réel sur le volant. Les icônes y sont remplacées par un carré contourné.
- La liste des sources s'ouvre sous le champ, pas dans une fenêtre flottante.
- Un profil importé est contrôlé à l'import (réglages non valides ignorés) ; un profil déjà enregistré n'est pas revérifié.
- Le Studio ne propose aucun réglage de position ni de taille des blocs : seuls les textes, les tailles de texte, les sources, les couleurs, la visibilité de certains encadrés, les écrans actifs et les images se règlent.

Pour signaler un écart entre ce manuel et ce que tu vois, voir [Dépannage](07-depannage.md#depannage-signaler).
