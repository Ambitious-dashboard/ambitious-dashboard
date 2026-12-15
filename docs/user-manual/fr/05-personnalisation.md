# Personnaliser le dashboard avec le Studio <a id="personnalisation"></a>

Ce chapitre explique, pas à pas, comment changer la disposition, les couleurs, les alertes, l'identité et les profils depuis l'onglet **Studio**.
La liste des boutons du Studio est dans [Les pages du plugin](04-pages.md#page-studio).

## Avant de commencer <a id="personnalisation-avant"></a>

- Le Studio règle le dashboard Ambitious **installé** (voir [Installation](02-installation.md#installation)).
- Tes réglages sont enregistrés dans le dossier de données du plugin, `%LocalAppData%\AmbitiousDashboard\`, pas dans le dossier de SimHub. Tu peux aussi exporter tes profils : voir [Exporter et importer](#studio-profil-fichier).
- L'aperçu du Studio est un **aperçu dessiné**, avec des valeurs d'exemple. Ce n'est pas une capture du volant.

## Choisir le volant et l'écran <a id="studio-cible"></a>

1. Menu **Volant** : choisis le volant à régler, ou « Ajouter un volant… » (format d'écran, nom facultatif). L'aperçu prend la résolution de ce volant.
2. Menu **Écran** : choisis l'écran affiché dans l'aperçu (écrans, drapeaux, alertes, autres).

## La disposition et les zones <a id="studio-ecran"></a>

Onglet **Dashboard**.

![Capture d’écran du Studio, onglet Dashboard : disposition et zone choisie](../img/studio-dashboard-fr.png)

*Studio, onglet Dashboard : capture dans SimHub (0.5.0), sans jeu lancé. L'aperçu est dessiné par le Studio.*

1. **Profil de classe** : « Par défaut », Hypercar, LMP2, LMP3, LMGT3 ou Nascar. La mention « (réglages propres) » signale un profil qui a ses propres réglages.
2. **Disposition** : « Classique ». « Centre compact » et la division des colonnes sont grisées : pas disponibles.
3. Clique une **zone** dans l'aperçu : colonne gauche, bloc central, colonne droite, les deux lignes du bas ou la barre du haut. Ces zones existent sur les écrans Course et Relatif.
4. **Quel widget dans cette zone ?** : bloc central, pneus, énergie et carburant, temps au tour, électronique, ou aucun.
5. **Apparence de la zone** : fond et contour des tuiles, épaisseur du trait, arrondi ; l'accent du bloc central.
6. **Électronique de** : « Voiture détectée » (standard, LMP2, LMP3, LMGT3 selon la voiture) ou un choix fixe.

### La barre du haut <a id="studio-barre"></a>

La barre se compose de blocs : Session, Météo, Fonctions, Pilote et numéro, Heure. Tu les ajoutes, retires et déplaces ; la barre a une, deux ou trois zones et 14 places. Les cinq blocs ne tiennent pas tous ensemble.

## Régler un élément <a id="studio-element"></a>

1. Clique dans une zone, puis sur un libellé, une valeur ou une tuile (ou choisis-le dans la liste de la zone).
2. Règle ce que le Studio propose : texte, taille, couleur, fond, contour, selon l'élément.
3. Un réglage marqué « NON DISPONIBLE SUR LE VOLANT » est grisé : il n'agit pas sur le volant.
4. « Rétablir cet élément » le remet d'origine.

### Les couleurs <a id="studio-element-couleur"></a>

Le même sélecteur s'ouvre partout : teinte, saturation, luminosité, code HEX (`#RRGGBB` ou `#AARRGGBB`) et « Valeur d'origine ».

### Nom et numéro du pilote <a id="studio-element-identite"></a>

Onglet **Identité**.

![Capture d’écran du Studio, onglet Identité : nom, numéro, fond et logo](../img/studio-identity-fr.png)

*Studio, onglet Identité : capture dans SimHub (0.5.0), avec l'identité livrée « Ambitious » numéro 1.*

1. Saisis le **nom** et le **numéro**.
2. Choisis l'**affichage du nom** : nom complet, initiale et nom, nom seul ou 3 lettres.
3. Règle la **taille du texte du nom** en pixels, si tu veux.
4. « Revenir au réglage d'origine » annule.

## Thèmes <a id="studio-themes"></a>

Onglet **Thèmes**.

![Capture d’écran du Studio, onglet Thèmes : thème général et palette de l’écran](../img/studio-themes-fr.png)

*Studio, onglet Thèmes : capture dans SimHub (0.5.0), sans jeu lancé.*

Quatre thèmes généraux : **Ambitious original**, **Endurance nuit**, **Contraste élevé** et **Graphite**. Un clic applique le thème ; « Défaire » revient en arrière.
Les couleurs des drapeaux et des pneus ne changent jamais.

## La palette de l'écran <a id="studio-roles"></a>

Sous le thème, la palette de l'écran affiché suit la palette globale tant que tu ne la changes pas.

| Couleur | Ce qu'elle désigne |
|---|---|
| Couleur principale | La couleur principale du thème |
| Couleur secondaire (libellés) | Les libellés et repères |
| Accent | Les contours et mises en avant |
| Fond des tuiles | Le fond des tuiles |
| Texte, Texte secondaire | Les valeurs, puis les textes discrets |

« Revenir à la palette globale » annule les couleurs propres à l'écran. Certains écrans suivent seulement le thème : leurs couleurs propres ne sont pas disponibles sur le volant.

## Les alertes <a id="studio-alertes"></a>

Onglet **Alertes**.

![Capture d’écran du Studio, onglet Alertes : emplacements et configuration](../img/studio-alerts-fr.png)

*Studio, onglet Alertes : capture dans SimHub (0.5.0), sans jeu lancé.*

1. **Où s'affichent les alertes** : barre du haut, gauche du centre, centre, droite du centre, en bas, ou tout l'écran.
2. Pour chaque alerte et drapeau, un **interrupteur** et, sauf pour les drapeaux, une **couleur**.
3. Clique une alerte pour la voir dans l'aperçu, puis clique son texte : tu règles la taille (8 à 200 pixels ; vide pour la taille d'origine) et, pour les textes qui ne viennent pas du jeu, le texte.
4. **Tester une alerte** : elle s'affiche aussi sur le volant, 15 secondes au plus. Elle s'arrête quand tu quittes l'onglet ou quand tu roules.

À savoir : une ligne plus large que son cadre est coupée ; une alerte qui dure (carburant bas, batterie faible) masque le bilan du tour ; l'aperçu montre le bilan du tour en haut même avec « En bas ».

## Fond et logo <a id="studio-fonds"></a>

Dans l'onglet **Identité**.

1. **Fond de l'écran** : « Choisir une image » ou « Rétablir le fond d'origine ».
2. **Logo de l'écran** : « Choisir une image » ou « Rétablir le logo d'origine ».
3. Sur l'écran **Veille**, fais glisser le logo dans l'aperçu ; la poignée en bas à droite change sa taille.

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

Supprimer un volant supprime ses profils, après une copie de sécurité.

## Exporter et importer <a id="studio-profil-fichier"></a>

**Exporter** : coche les profils, puis « Exporter la sélection ». Le fichier `.ambitious-profiles` emporte tout pour refaire le même dashboard : réglages, règles des voitures, volant, boutons, langue et images.

**Importer** : « Importer un fichier ». Si des profils ont déjà des réglages, le plugin demande quoi faire : « Ignorer », « Remplacer » ou « Renommer » (garder les deux). Tes réglages précédents sont sauvegardés avant.

Les conflits à l'import et l'import après une désinstallation complète n'ont pas encore été essayés.

## Les écrans du dashboard <a id="personnalisation-ecrans"></a>

- **Écrans de rotation** : Course et Relatif. Ce sont eux que les boutons du volant font défiler (voir [Boutons](04-pages.md#page-buttons)).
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
