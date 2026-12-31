# Personnaliser le dashboard avec le Studio <a id="personnalisation"></a>

Ce chapitre explique, pas à pas, comment changer la disposition, les couleurs, les alertes et les profils depuis l'onglet **Studio**.
La liste des boutons du Studio est dans [Les pages du plugin](04-pages.md#page-studio).

## Avant de commencer <a id="personnalisation-avant"></a>

- Le Studio règle le dashboard Ambitious **installé** (voir [Installation](02-installation.md#installation)).
- Tes réglages sont enregistrés dans le dossier de données du plugin, `%LocalAppData%\AmbitiousDashboard\`, pas dans le dossier de SimHub. Tu peux aussi exporter tes profils : voir [Exporter et importer](#studio-profil-fichier).
- L'aperçu du Studio est un **aperçu dessiné**, avec des valeurs d'exemple. Ce n'est pas une capture du volant.

## Choisir le volant et l'écran <a id="studio-cible"></a>

1. Menu **Volant** : choisis le volant à régler, ou « Ajouter un volant… » (format d'écran, nom facultatif). L'aperçu prend la résolution de ce volant.
2. Menu **Écran** : choisis l'écran affiché dans l'aperçu (écrans, drapeaux, alertes, autres).
3. Menu **Profil de classe** : « Par défaut », Hypercar, LMP2, LMP3, LMGT3 ou Nascar. La mention « (réglages propres) » signale un profil qui a ses propres réglages. Quand une classe est choisie, chaque onglet (Thèmes, Identité, Dashboard, Alertes) a un interrupteur **Synchro avec Default** : activé, la classe suit Default pour les couleurs, le fond, la disposition ou les alertes ; modifier une valeur dans la classe le désactive ; le réactiver supprime les valeurs propres de cette catégorie.

## La disposition et les zones <a id="studio-ecran"></a>

Onglet **Dashboard**.

![Capture d’écran du Studio, onglet Affichage : disposition et zone choisie](../img/studio-dashboard-fr.png)

*Studio, onglet Affichage : capture dans SimHub (0.5.0), sans jeu lancé. L'aperçu est dessiné par le Studio.*

1. **Disposition** : « Classique » ou « Centre compact ». « Centre compact » rétrécit le bloc central et remplace les deux lignes du bas par une seule barre : les aides électroniques de la classe (MAP partout, ABS sur LMGT3 seulement, coupure de l'antipatinage sur Hypercar et Nascar), puis FUEL (L), FUEL LAPS, et VE % et VE LAPS sur les classes qui ont l’énergie virtuelle (toutes sauf LMP2). Les cases sont centrées ; chacune se règle comme en Classique (cliquer la case dans l’aperçu) et une case masquée disparaît, les autres se rapprochent. La batterie du bloc central n’existe que sur Hypercar. Elle s’applique aux écrans Course et Relatif. Les widgets choisis pour les lignes du bas sont conservés pour « Classique ». La division des colonnes est grisée : pas disponible.
2. Clique une **zone** dans l'aperçu : colonne gauche, bloc central, colonne droite, les deux lignes du bas ou la barre du haut. Ces zones existent sur les écrans Course et Relatif. La zone choisie est entourée en jaune pointillé ; une fois la zone choisie, clique un élément ou une case : il est entouré en bleu plein.
3. **Quel widget dans cette zone ?** : bloc central, pneus, énergie et carburant, temps au tour, électronique, ou aucun.
5. **Apparence de la zone** : fond et contour des tuiles, épaisseur du trait, arrondi ; l'accent du bloc central.
6. **Électronique de** : « Voiture détectée » (standard, LMP2, LMP3, LMGT3 selon la voiture) ou un choix fixe.

### Le style du widget Pneus <a id="studio-pneus"></a>

Dans la colonne gauche, le bloc central ou la colonne droite, clique sur la carte **Pneus** de « Quel widget dans cette zone ? » : une fenêtre propose cinq styles. Rien ne change avant « Enregistrer » dans cette fenêtre ; « Annuler » ne touche à rien.

| Style | Ce qu'on voit |
|---|---|
| « Cartes en miroir » | Quatre cartes, barre d'usure sur le bord extérieur (proposé au premier choix) |
| « Cartes, barres à gauche » | Quatre cartes, barre d'usure toujours à gauche |
| « Panneau à barres » | Un seul panneau, barres d'usure sur les bords |
| « Panneau à anneaux » | Un seul panneau, anneaux d'usure |
| « Original » | Le widget Pneus d'origine, inchangé. C'est celui d'un profil existant |

Le style vaut pour tout le dashboard. Les deux lignes du bas, et la colonne droite des écrans carrés, gardent le widget « Original ». Comme les autres réglages, il est appliqué au volant quand tu enregistres dans le Studio.

### Le style du bloc central <a id="studio-centre"></a>

Comme pour Pneus, une fenêtre propose six styles pour le bloc central, chacun avec son aperçu.

| Style | Ce qu'on voit |
|---|---|
| « Rapport en tuile » | Le rapport dans une tuile, les fonctions sur une rangée dessous |
| « Bandeau d'icônes » | Un très grand rapport, un bandeau de grandes tuiles de fonctions |
| « Icônes de chaque côté » | Un rapport immense, deux tuiles de fonctions de chaque côté |
| « Pédales + icônes » | Un rapport immense entre deux barres de pédales, les fonctions dessous |
| « Classique » | Le bloc de la 0.5.4 sans les fonctions, qui restent dans la barre du haut |
| « Ancien modèle » | Le bloc de la 0.5.3 : écart et barres de secteurs dedans, les trois temps seuls |

Dans les quatre premiers styles, les fonctions (phares, essuie-glaces, moteur, déploiement) sont dans le bloc ; le widget Fonctions de la barre du haut peut alors être retiré. L'écart et les secteurs sont dans la colonne Lap times, sauf en « Ancien modèle ». Un profil écrit par la 0.5.3 s'ouvre en « Ancien modèle », avec ses réglages.

Sur Hypercar, « Apparence de la batterie » propose « Segments », « Icône de batterie » (une pile avec le pourcentage, des chevrons animés et une tuile Deploy / Regen / Idle, « OFF » quand le moteur électrique est coupé) et « Tuiles carrées ». Ce choix ne s'applique pas à « Classique » ni à « Ancien modèle ».

### La barre du haut <a id="studio-barre"></a>

La barre se compose de blocs : Session, Météo, Fonctions, Pilote et numéro, Heure, Électronique, Système moteur et Carburant. Tu les ajoutes, retires et déplaces ; la barre a une, deux ou trois zones et 14 places. Les blocs ne tiennent pas tous ensemble. Clique un bloc de la barre dans l'aperçu : tu peux le déplacer à gauche, à droite ou le retirer. Une barre garde toujours au moins un bloc.

## Régler un élément <a id="studio-element"></a>

1. Clique dans une zone, puis sur un libellé, une valeur ou une tuile (ou choisis-le dans la liste de la zone).
2. Règle ce que le Studio propose : texte, taille, couleur, fond, contour, selon l'élément.
3. Un réglage marqué « NON DISPONIBLE SUR LE VOLANT » est grisé : il n'agit pas sur le volant.
4. « Rétablir cet élément » le remet d'origine.

### Les couleurs <a id="studio-element-couleur"></a>

Le même sélecteur s'ouvre partout : teinte, saturation, luminosité, code HEX (`#RRGGBB` ou `#AARRGGBB`) et « Valeur d'origine ».

Une tuile se règle par son fond, son contour, la couleur du libellé et le fond du libellé. Le fond du libellé est transparent tant que tu n'en choisis pas un, pour que le libellé ne coupe pas le contour de la tuile ; le bouton « Transparent » du sélecteur le remet transparent.

### Nom et numéro du pilote <a id="studio-element-identite"></a>

Clique le nom ou le numéro dans l'aperçu (ou saisis-les à l'étape « Qui pilote ? » de l'assistant).

1. Saisis le **nom** et le **numéro**.
2. Choisis l'**affichage du nom** : nom complet, initiale et nom, nom seul ou 3 lettres.
3. Règle la **taille du texte du nom** en pixels, si tu veux.
4. « Revenir au réglage d'origine » annule.

## Thèmes <a id="studio-themes"></a>

Onglet **Thèmes**.

![Capture d’écran du Studio, onglet Thèmes : thème général et palette de l’écran](../img/studio-themes-fr.png)

*Studio, onglet Thèmes : capture dans SimHub (0.5.0), sans jeu lancé.*

Quatre thèmes généraux : **Ambitious original**, **Endurance nuit**, **Contraste élevé** et **Graphite**. Un clic applique le thème ; « Défaire » revient en arrière.

**Mes thèmes** : sous les thèmes livrés, la carte « + » ouvre une fenêtre pour nommer les couleurs affichées et les enregistrer (« Enregistrer le thème »). Un thème enregistré s’applique d’un clic comme un thème livré ; une fois choisi, « Renommer » et « Supprimer » apparaissent dessous. Un thème est un jeu de couleurs seulement (pas de fond, de disposition ni d’alertes), avec les palettes d’écran que tu as réglées : l’appliquer les rend sur chaque écran, Menu compris, et un écran sans palette dans le thème suit de nouveau les couleurs générales. Un thème enregistré avant cette version, et les thèmes livrés, laissent les palettes d’écran comme elles sont ; il est commun à tous les profils, un nom déjà pris reçoit « (2) ». Il est exporté et importé avec le profil Default : à l’import, les thèmes du fichier s’ajoutent aux tiens sans en remplacer.
Les couleurs des drapeaux et des pneus ne changent jamais.

Le thème choisi colore aussi les contours des tuiles, leurs fonds et le menu du volant. Quand tu as changé la palette, **Mettre à jour le thème** (à côté de « Renommer » et « Supprimer ») l'enregistre dans le thème choisi. Un texte en Accent est éclairci au besoin pour rester lisible sur le fond des tuiles.

## La palette de l'écran <a id="studio-roles"></a>

Sous le thème, la palette de l'écran affiché (choisis l'écran avec le sélecteur « Écran » en haut). Dessous, la liste « Appliquer à » : « Tous les écrans » et une case par écran. Tant qu'aucun écran n'a de palette propre, tout est coché : changer une couleur règle les couleurs générales du thème, donc tous les écrans, Menu compris. Décocher un écran le remet sur la palette globale ; cocher un écran lui applique la palette affichée comme palette propre (un point marque les écrans qui en ont une). Quand l'écran affiché a une palette propre, les cases cochées sont les écrans qui la partagent et un changement de couleur les atteint tous ; cocher « Tous les écrans » en fait alors le thème général et supprime les autres palettes propres. Les pastilles de couleur d'un thème suivent le même ordre que la palette.

| Couleur | Ce qu'elle désigne |
|---|---|
| Couleur principale | Le menu du volant : cadre de la page choisie, capsules de valeur |
| Couleur secondaire (libellés) | Les freins et les voyants de rapport |
| Accent | Les contours des tuiles, et dans le menu les titres, les flèches et l'icône de la page choisie |
| Fond des tuiles | Le fond de toutes les tuiles, y compris la barre du haut, le bloc central, l'écart et les secteurs |
| Texte | Les valeurs |
| Texte secondaire | Les libellés, les unités et les titres |

Les couleurs d'état (écart, secteurs, batterie, types de pneus) restent fixes.

Les écrans d'alerte et de drapeaux suivent seulement le thème.

## Les alertes <a id="studio-alertes"></a>

Onglet **Alertes**.

![Capture d’écran du Studio, onglet Alertes : emplacements et configuration](../img/studio-alerts-fr.png)

*Studio, onglet Alertes : capture dans SimHub (0.5.0), sans jeu lancé.*

1. **Disposition des alertes** : barre du haut, gauche du centre, centre, droite du centre, en bas, ou tout l'écran.
2. **Style des alertes** : « Choisir un style… » ouvre deux styles. « Ambitious » est la barre pleine d'origine ; « Contour » est une barre sombre au contour lumineux, avec un bloc icône à la couleur de l'alerte. Le style vaut pour les alertes (antipatinage, coupure de l'antipatinage, répartition de freinage, MAP, Lift & Coast, Damage, Battery low, Low fuel, Engine off, Engine stall, bilan du tour). Les six drapeaux (jaune, bleu, vert, Full course yellow, rouge, damier) ont un seul design, identique dans les deux styles et repris des fichiers de l'équipe EDS : une bande pleine de la couleur du drapeau, un pictogramme (mât et drapeau) à gauche, le titre à gauche à côté du pictogramme et le détail dessous, en noir (en blanc sur le drapeau rouge), et un damier aux deux extrémités pour le drapeau à damier. Dans la barre du haut, c'est exactement le design EDS ; aux autres emplacements, la même disposition est mise à l'échelle de la bande.

En style « Contour », le bilan du tour prend le design EDS : une carte sombre au contour fin, le bandeau (position, dernier tour, écart au meilleur de la session, meilleur tour personnel, meilleur de la session), le grand écart du dernier tour, l'écart du dernier tour au meilleur personnel et les quatre valeurs d'énergie. le titre « LAP n » (le tour qui vient d'être fini), les trois cartes de secteurs (le temps du secteur au dernier tour, vert « PB » quand c'est ton meilleur de ce secteur, sinon rouge avec l'écart). Le « BEST » violet des cartes de secteurs n'est pas dessiné : le jeu ne donne pas le meilleur secteur de la session. L'aperçu du Studio de ce bilan suit le style des alertes : le design d'origine en « Ambitious », le design Contour en « Contour ».

Le bilan du tour a son propre style (Ambitious ou Contour) et sa propre apparence (Sombre ou Clair) : dans l'onglet Alertes, sélectionne le bilan du tour et utilise les deux lignes « Style » et « Apparence ». Le fond et les textes viennent de l'apparence, jamais de la Main colour ; le thème ne donne que les contours, éclaircis ou assombris pour rester lisibles.
3. **Durée d'affichage (s)** : combien de secondes restent affichées les alertes à durée (antipatinage, coupure de l'antipatinage, répartition de freinage, MAP, Damage, bilan du tour). 3 secondes par défaut, de plus de 0 à 60. Les drapeaux et les alertes d'état restent affichés tant qu'ils sont actifs.
3. Pour chaque alerte et drapeau, un **interrupteur** et, sauf pour les drapeaux, une **couleur**.
4. Clique une alerte pour la voir dans l'aperçu, puis clique son texte : tu règles la taille (8 à 200 pixels ; vide pour la taille d'origine) et, pour les textes qui ne viennent pas du jeu, le texte. Les alertes de réglage (antipatinage, coupure de l'antipatinage, répartition de freinage, MAP) n'affichent que le nom et la valeur, sauf en plein écran.
5. **Tester une alerte** : elle s'affiche aussi sur le volant, 15 secondes au plus. Elle s'arrête quand tu quittes l'onglet ou quand tu roules.

À savoir : un texte plus large que sa place finit par « … » ; sur la bande Contour, le fond est noir et le détail est éclairci si sa couleur serait illisible ; une alerte qui dure (carburant bas, batterie faible) masque le bilan du tour ; l'aperçu montre le bilan du tour en haut même avec « En bas ».

## Fond et logo <a id="studio-fonds"></a>

Dans l'onglet **Affichage**, clique le fond ou le logo dans l'aperçu.

1. **Fond de l'écran** : choisis **Image** ou **Couleur**. Pour une image : « Choisir une image » ; « Retirer » apparaît quand une image est utilisée. Pour une couleur : la pastille ouvre le choix de couleur ; « Réinitialiser » apparaît quand une couleur est utilisée.
2. Dessous, **Appliquer à** : les écrans cochés sont ceux qui recevront le prochain choix. Ouvrir un écran dans l'aperçu coche cet écran seul, plus les écrans qui montrent déjà la même image ou la même couleur. « Choisir une image » et le carré de couleur ne changent que les écrans cochés ; les autres écrans gardent leur image ou leur couleur, chaque écran peut donc avoir la sienne. Le fichier utilisé par l'écran montré s'affiche à côté des boutons (rien s'il n'en a pas en propre) ; tout écran qui a un fond montre un point après son nom et son nom de fichier, coché ou non. Cocher un écran lui donne l'image ou la couleur de l'écran montré (s'il en a une) ; décocher un écran lui rend son fond d'origine. « Retirer » et « Réinitialiser » rendent le fond d'origine aux écrans cochés qui l'utilisaient. Un clic sur le fond de l'aperçu ouvre ce bloc.
3. **Logo de l'écran** : « Choisir une image » ou « Rétablir le logo d'origine ».
4. Sur l'écran **Veille**, fais glisser le logo dans l'aperçu ; la poignée en bas à droite change sa taille.

Formats acceptés : PNG ou JPEG, 10 Mo au maximum, 4096 pixels au maximum de chaque côté.

## Enregistrer, défaire, refaire <a id="studio-enregistrer"></a>

1. Rien n'est appliqué au dashboard tant que tu n'as pas cliqué sur **Enregistrer**.
2. **Défaire** et **Refaire** parcourent tes changements.
3. **Annuler** abandonne les modifications non enregistrées.
4. **Tout rétablir…** remet d'origine tous les réglages du profil choisi (disposition, couleurs, images, éléments). Le nom et le numéro du pilote sont conservés.

## Brouillon retrouvé et lecture seule <a id="studio-brouillon"></a>

- Si SimHub s'est fermé avec des modifications non enregistrées, le Studio propose de les **Reprendre** ou de les **Abandonner**.
- Si le profil vient d'une version plus récente du plugin, il est en lecture seule : mets le plugin à jour.

## Mes volants et leurs profils <a id="studio-profils"></a>

Onglet **Profils**.

![Capture d’écran du Studio, onglet Profils : mes volants et leurs profils](../img/studio-profiles-fr.png)

*Studio, onglet Profils : capture dans SimHub (0.5.0), volant non connecté.*

Chaque volant a ses profils. Ouvre un volant pour les voir ; son état est « Connecté », « Non connecté » ou « Écran non associé ».

| Geste | Effet |
|---|---|
| « + Nouveau profil » | Crée un profil |
| Crayon | Le renomme. Le nom est commun à tous les volants |
| Copie | Le duplique sous « nom (copie) », puis demande son nom |
| Corbeille | Le supprime pour tous les volants ; les règles qui y mènent sont retirées. « Défaut » ne se supprime pas |
| « Copier vers » | Copie les profils cochés vers un volant de même résolution ; les mêmes profils de ce volant sont remplacés, après une copie de sécurité |

Dans la liste **Volant** du Studio, chaque volant a « Renommer » et « Supprimer », et « Ajouter un volant… » est en bas. Le nom (60 caractères au plus ; vide = « Volant N ») s'affiche partout. Supprimer un volant supprime ses profils, après une copie de sécurité.

## Exporter et importer <a id="studio-profil-fichier"></a>

**Exporter** : coche les profils, puis « Exporter la sélection ». Le fichier `.ambitious-profiles` emporte tout pour refaire le même dashboard : réglages, règles des voitures, volant, boutons, langue et images.

**Importer** : « Importer un fichier ». Si le fichier remplace des réglages existants, une fenêtre demande : « Votre configuration actuelle va être remplacée par celle de ce fichier. Continuer ? » (Oui / Non). Avec « Oui », tout ce que contient le fichier est appliqué, comme dans l'assistant, et le dashboard est installé ou mis à jour ; tes réglages précédents sont sauvegardés avant. Avec « Non », rien ne change. Un fichier identique à ta configuration ne demande rien.

L'import après une désinstallation complète n'a pas encore été essayé.

## Le menu du volant <a id="studio-menu"></a>

Le menu (« Ambitious Menu ») s'affiche sur le volant avec le bouton « Ouvrir ou fermer le menu ». Il a six pages : Session, Carburant (litres et énergie virtuelle, tours restants pour chacune, ce qu'il faut ajouter au stand et un avertissement si un tour de plus ne passerait pas), Pneus, Électronique, Pitstop et Dash. Il affiche les vraies valeurs de LMU. Session apparaît quand une session est détectée ; Carburant, Pneus, Électronique et Pitstop quand la voiture est démarrée (moteur allumé). Sinon la page dit « Informations en attente, aucune session démarrée » ou « Informations en attente, véhicule non démarré ». Dash est toujours disponible. Électronique est en lecture seule. Sur Pitstop, tu règles depuis le volant l'énergie virtuelle, le fuel ratio, les pneus, l'aéro, les pressions, les conduits, les freins et les réparations : le changement est fait dans le jeu, comme au menu des stands, y compris en roulant et en ligne. Il passe par l'interface locale du jeu, qui n'est pas documentée : une mise à jour de LMU peut le casser.

Il se parcourt à deux niveaux. Sur les menus, on choisit la page ; on entre dans ses réglages avec OK. Dans les réglages, on choisit la ligne et on change sa valeur avec gauche, droite ou OK. « Retour » revient des réglages aux menus. Il ne ferme jamais le menu : seul le bouton « Ouvrir ou fermer le menu » le fait (la ligne « Ouvrir l'écran » de la page Dash le ferme aussi, pour montrer l'écran). Les pages Session et Pneus n'ont rien à régler. Le menu rouvre là où on l'a quitté.

| Présentation | Choisir la page | Entrer | Revenir aux menus |
|---|---|---|---|
| « Menus sur le côté » | Haut, bas | Droite ou OK | Retour |
| « Menus en haut (style MFD) » | Gauche, droite | Bas ou OK | Retour, ou Haut sur la première ligne |

Dans le Studio, choisis l'écran **Menu** dans le sélecteur d'écran, puis l'onglet « Affichage » :

- « Disposition » : les deux présentations ;
- « Apparence » : quatre couleurs (accent, fond de la barre de menus, fond des réglages, texte) et deux tailles (texte des lignes, titre). Les couleurs suivent la palette de l'écran Menu (onglet Thèmes, comme sur les autres écrans), qui suit elle-même le thème général, tant que tu n'en choisis pas une ici ; « Origine » revient à cette palette ou à la taille par défaut ;
- « Tout rétablir… » remet, sur cet écran, toutes les apparences du menu au thème, sans toucher à la disposition ni aux autres écrans.

Ces réglages font partie du profil : ils sont exportés et importés avec lui.

## Les écrans du dashboard <a id="personnalisation-ecrans"></a>

- **Écrans de rotation** : Course et Relatif. Ce sont eux que les boutons du volant font défiler (voir [Commandes](04-pages.md#page-buttons)).
- **Autres écrans** : Veille, contact coupé, limiteur de vitesse aux stands.
- **Alertes et drapeaux** : un seul écran d'alertes ; le plugin décide quoi afficher, une alerte à la fois, les drapeaux avant les réglages. Le bilan du tour est une alerte.
- Les alertes ne s'affichent pas sur les écrans de veille et contact coupé.

Aperçus dessinés dans le Studio (valeurs d'exemple) :

![Aperçu dessiné de l'écran Course dans le Studio, avec des valeurs d'exemple : pas une capture du volant](../img/dashboard-course-all.png)

*Aperçu dessiné dans le Studio, pas une capture du volant.*

![Aperçu dessiné de l'écran Relatif dans le Studio, avec des valeurs d'exemple : pas une capture du volant](../img/dashboard-relative-all.png)

*Aperçu dessiné dans le Studio, pas une capture du volant. Les noms de pilotes sont remplacés par des pastilles blanches.*

## Limites connues de l'aperçu <a id="personnalisation-limites"></a>

- L'aperçu peut différer du rendu réel sur le volant.
- Le patinage mesuré par l'antipatinage n'est pas affiché.
- Le Studio ne déplace pas les zones elles-mêmes : tu choisis le widget de chaque zone et l'ordre des blocs de la barre du haut.

Pour signaler un écart entre ce manuel et ce que tu vois, voir [Dépannage](07-depannage.md#depannage-signaler).
