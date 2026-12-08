# Les pages du plugin <a id="pages"></a>

Le plugin a 5 pages.
Chaque page est un onglet en haut de la fenêtre. Depuis la 0.4.2, l'Installation, les Mises à jour et les Langues sont des sections de la page Réglages.
Ce chapitre décrit les pages une par une, dans l'ordre des onglets.

Pour chaque page, tu trouves :

- à quoi elle sert ;
- ce que tu vois ;
- ce que fait chaque bouton ;
- les états possibles ;
- ce qui est « à prouver en recette ».

La mention « à prouver en recette » vient de la 0.3 et signale une fonction dont l'essai n'est pas consigné dans ce manuel. Plusieurs ont été essayées depuis par le mainteneur, dans SimHub.
Le tableau [Fonctions et statuts](91-fonctions-statuts.md#fonctions-statuts) en donne la liste.

## Le cadre commun <a id="pages-cadre"></a>

Toutes les pages partagent le même cadre : un en-tête, une barre d'onglets et, parfois, un bandeau.

### L'en-tête <a id="cadre-entete"></a>

L'en-tête montre le logo, le nom « Ambitious Dashboard » et le numéro de version.
Le plugin masque le titre que SimHub dessine au-dessus de sa page, pour qu'il n'y en ait qu'un, et le rend quand tu changes de page de SimHub. Si ce titre est introuvable, le plugin retire le sien (à prouver en recette).
L'état se lit dans les pages : la voiture sur l'Accueil et Véhicule, le dashboard sur l'Accueil et Installation, les mises à jour sur l'Accueil et Mises à jour.

### La barre d'onglets <a id="cadre-onglets"></a>

Les onglets sont : Accueil, Studio, Boutons, Véhicule, Réglages.
Quand la fenêtre est étroite, deux flèches font défiler les onglets.

| Touche | Effet |
|---|---|
| Tab, Maj+Tab | Passent à l'élément suivant, au précédent |
| Flèche gauche, flèche droite | Passent d'un onglet à l'autre quand la barre d'onglets a le focus |

Aucun raccourci n'est prévu pour changer de page : Ctrl+chiffre et Ctrl+Tab sont retirés. Ctrl+Page suivante et Ctrl+Page précédente n'ont pas été retirées et peuvent encore fonctionner quand la barre d'onglets a le focus : c'est « à prouver en recette ».

### Les bandeaux <a id="cadre-bandeaux"></a>

Un bandeau apparaît sous les onglets quand il y a quelque chose à savoir.

| Bandeau | Quand | Bouton |
|---|---|---|
| « Impossible d'écrire dans le dossier de SimHub » | Windows refuse l'écriture | « Voir comment faire » : ouvre Réglages, section Installation ; le message demande de relancer SimHub en administrateur |
| « Le plugin a rencontré un problème » | Une erreur est survenue | Aucune : relance SimHub |
| « L'interface n'a pas pu s'afficher » | L'interface a échoué à s'afficher. Un détail pour le support est donné | Aucun |

### Les captures de ce manuel <a id="cadre-captures"></a>

- Les captures viennent d'un banc d'essai hors SimHub. Les données sont des exemples : « simulé », pas réel.
- Le numéro de version visible sur une capture est celui du banc d'essai du moment. Il change d'une capture à l'autre.
- Les images du dashboard sont des aperçus dessinés par le Studio. Ce ne sont pas des captures du volant.
- Certaines captures montrent la version précédente de l'interface, où l'Installation et les Mises à jour étaient des onglets. L'onglet Diagnostic n'existe plus.

## Accueil <a id="page-home"></a>

### À quoi sert cette page <a id="home-role"></a>

L'Accueil répond à la question « Où en suis-je ? ».
Il montre le jeu, la voiture, la classe, le profil et l'état du dashboard.
C'est la page qui s'ouvre en premier.

### Ce que tu vois <a id="home-voir"></a>

![Capture d'écran de la page Accueil : jeu, voiture, classe et profil détectés, état du dashboard](../img/home-ok-fr.png)

*Capture d'écran de la page Accueil, prise sur le banc d'essai hors SimHub. Données d'exemple : la voiture est fictive.*

La page contient trois blocs.

| Bloc | Contenu |
|---|---|
| « Où en suis-je ? » | Jeu, Voiture, Classe, Profil. Une étiquette à droite donne l'état (par exemple « Détectée »). Une ligne rappelle de vérifier dans SimHub que le dashboard Ambitious est affiché |
| Carte « Ambitious Dashboard » | L'état du dashboard installé et sa description. Par exemple « Installé dans DashTemplates, identique à la version… » |
| Ligne « Plugin » | La version du plugin, la dernière vérification et l'état des mises à jour. Elle n'apparaît pas sur la capture : le banc d'essai ne la montrait pas |

Quand une opération se termine, un message s'affiche en haut de la page.
Il résume le résultat.

### Les boutons <a id="home-boutons"></a>

| Bouton | Ce qu'il fait | Statut |
|---|---|---|
| « Voir le véhicule et les profils » | Ouvre la page Véhicule | À prouver en recette |
| Bouton principal de la carte du dashboard (« Installer », « Mettre à jour », « Réparer », « Vérifier », « Ouvrir dans SimHub » selon l'état) | Fait la même chose que sur la page Installation. « Installer » demande une confirmation : deux clics en tout | À prouver en recette |
| « Voir les détails » | Ouvre la page Installation | À prouver en recette |
| Lien de la ligne « Plugin » | Ouvre la page Mises à jour | À prouver en recette |
| Boutons du message de fin d'opération (« Ouvrir le dossier des sauvegardes », « Ouvrir le dossier », « Ouvrir dans SimHub », « Affecter à l'appareil », « Fermer ») | Ouvrent un dossier, lancent l'aide à l'affectation ou ferment le message | À prouver en recette |

### Les états <a id="home-etats"></a>

| État affiché | Ce que ça veut dire |
|---|---|
| « En attente du jeu » | Le jeu n'est pas lancé. Lance Le Mans Ultimate : la voiture et son profil apparaîtront ici |
| « Détectée » | Le jeu et la voiture sont lus |
| « Classe inconnue : profil neutre » | La voiture n'est pas dans le catalogue. Un profil neutre s'applique |
| « Jeu non pris en charge » | Seul Le Mans Ultimate est pris en charge |
| « Dashboard adapté » | Le dashboard est adapté à la voiture détectée |
| « Prêt à rouler » | La voiture est détectée et le dashboard est lu. Le plugin ne l'affiche pas sans avoir lu le dashboard |
| « Aucune voiture en piste » | Choisis une voiture, elle apparaîtra ici |
| « Chargement » | Le plugin lit l'état. Il n'y a rien à faire |

### À prouver en recette <a id="home-recette"></a>

- La lecture du jeu, de la voiture, de la classe et du profil depuis SimHub.
- Le changement de voiture pendant que SimHub tourne.
- L'état « Prêt à rouler ».
- L'installation du dashboard depuis cette page.

## Studio <a id="page-studio"></a>

### À quoi sert cette page <a id="studio-role"></a>

Le Studio règle l'apparence du dashboard : couleurs, textes, tailles, sources de données et images.
Un aperçu dessiné te montre l'écran que tu règles.
Le détail pas à pas est dans [Personnalisation](05-personnalisation.md#personnalisation) et [Les thèmes](05-personnalisation.md#studio-themes).

### Ce que tu vois <a id="studio-voir"></a>

![Capture d'écran de la page Studio : aperçu dessiné de l'écran Course et réglage d'un élément](../img/studio-selected-fr.png)

*Capture d'écran de la page Studio, prise sur le banc d'essai hors SimHub. L'aperçu est dessiné par le Studio, avec des valeurs d'exemple : ce n'est pas un rendu du volant.*

![Capture d'écran de la page Studio : thèmes et palette de rôles](../img/studio-palette-fr.png)

*Capture d'écran de la page Studio, onglet « Palette de rôles », prise sur le banc d'essai hors SimHub.*

La page a deux colonnes.

| Zone | Contenu |
|---|---|
| En haut | « Je règle » (« Tous les véhicules » ou un profil de voiture), « Importer un profil », « Exporter le profil » |
| À gauche | L'aperçu de l'écran, puis la carte « Écran et images » |
| À droite | Le choix de l'écran (flèches et liste), puis deux onglets : « Palette de rôles » et « Élément sélectionné » |
| En bas à droite | La barre d'actions : « Enregistrer », « Abandonner », « Défaire », « Refaire », « Tout rétablir » |

Le Studio règle les écrans du dashboard : Course, Relatif, Veille, Bilan du tour, alertes, drapeaux…
Les écrans de la rotation (ceux que les boutons font défiler) sont Course et Relatif.

### Les boutons <a id="studio-boutons"></a>

| Bouton ou réglage | Ce qu'il fait |
|---|---|
| « Je règle » | Choisit ce que tu règles : « Tous les véhicules », ou le profil d'une voiture. Pour une voiture, seuls les réglages que tu changes s'appliquent à elle ; le reste suit le profil global |
| « Importer un profil » | Charge un fichier de profil (`.ambitious-profile.json`). L'import remplace le profil global : choisis d'abord « Tous les véhicules ». Tu peux annuler l'import |
| « Exporter le profil » | Écrit ton profil dans un fichier. Le nom proposé est `mon-profil.ambitious-profile.json`. Si le fichier existe, le plugin demande avant de le remplacer |
| Flèches et liste « Écran » | Change l'écran affiché dans l'aperçu |
| Onglet « Palette de rôles » | Règle les couleurs par famille d'éléments. Voir plus bas |
| Onglet « Élément sélectionné » | Règle un seul élément, celui que tu as cliqué dans l'aperçu |
| Un clic sur l'aperçu | Sélectionne un élément. Un second clic le désélectionne |
| « Chercher un élément » | Filtre la liste des éléments de l'écran par leur nom |
| « Revenir à la liste » | Ferme le réglage d'un élément et montre la liste |
| Titre ou texte | Change le texte d'un élément. Les éléments sans texte réglable ne le proposent pas |
| « Source de la valeur » | Choisit quelle donnée alimente une valeur. La liste ne propose que les sources compatibles. Une source peut porter « À confirmer en jeu » |
| Couleur | Change la couleur d'un élément. Écris-la en #RRGGBB, ou en #AARRGGBB pour une couleur translucide. « Appliquer » valide, « Fermer » referme, « Revenir au rôle » rend la couleur du rôle |
| « Taille du texte » | Agrandit (+) ou réduit (−) le texte, en pourcentage |
| « Visible » / « Masqué » | Montre ou cache un élément |
| « Rétablir cet élément » | Rend à l'élément son réglage d'origine |
| « Cet écran fait partie de la rotation » | Interrupteur. Un écran de sécurité ne peut pas être désactivé. Le dernier écran principal actif non plus |
| « Rétablir cet écran » | Rend à l'écran ses réglages d'origine |
| Images | Choisit la cible (fond de tous les écrans, fond d'un écran, logo de la page de veille), puis « Origine » ou « Image ». « Choisir une image » ouvre une fenêtre de choix. « Retirer l'image » rend le fond d'origine. « Flou », « Assombrissement » et « Cadrage » règlent l'image. Formats : PNG ou JPEG, 10 Mo au maximum, 4096 pixels au maximum de chaque côté |
| Thèmes | Quatre thèmes : « Origine A5 », « Endurance nuit », « Contraste élevé », « Graphite ». Un clic applique le thème. Le thème actuel porte l'étiquette « Thème actuel » |
| Rôles | Sept rôles : « Couleur principale », « Couleur secondaire (libellés) », « Accent », « Fond des tuiles », « Texte », « Texte secondaire », « Détails et repères ». Changer un rôle change tous ses éléments |
| « Avancé » | Interrupteur de la palette. Il montre des réglages supplémentaires, comme le fond sombre et le voile |
| « Voir les zones » / « Masquer les zones » | Contourne sur l'aperçu les zones colorées par un rôle |
| « Revenir à l'origine » | Rend au rôle sa couleur d'origine |
| « Enregistrer » | Enregistre tes réglages. Rien n'est enregistré avant ce clic |
| « Abandonner » | Abandonne les modifications non enregistrées |
| « Défaire » / « Refaire » | Annule ou rétablit une modification. 50 modifications au maximum |
| « Tout rétablir » | Remet tous les réglages à l'origine |

Certains éléments sont affichés « Non réglable (design fixe) ».
Tu peux les regarder, pas les changer.

### Les états <a id="studio-etats"></a>

| État | Ce que ça veut dire |
|---|---|
| « Premier lancement » | Profil d'origine : rien n'a encore été changé |
| « Brouillon retrouvé » | Des modifications non enregistrées ont été retrouvées. « Reprendre » les garde, « Abandonner » les jette |
| « Pas encore enregistré » / « Modifications non enregistrées » | Tu as changé quelque chose sans enregistrer. Le plugin te demande avant de changer de cible |
| « Tout est enregistré » | Il n'y a rien à enregistrer |
| « Lecture seule » | Le profil est en lecture seule : tu peux le regarder, pas le modifier. Cela arrive par exemple si le profil vient d'une version plus récente |
| « Enregistrement impossible » | Disque plein, accès refusé ou erreur de disque. Tes modifications sont gardées : libère de la place ou vérifie les droits, puis réessaie |
| « Aperçu indisponible » | L'aperçu n'a pas pu être chargé. La liste des éléments et les réglages restent utilisables |
| « Écran désactivé » | L'écran est hors de la rotation. L'élément n'apparaît plus |
| « Valeur indisponible » | L'aperçu affiche « — » |
| « Copie de sécurité absente » | La copie de sécurité de tes modifications n'a pas pu être écrite. Enregistre dès que possible |

### À prouver en recette <a id="studio-recette"></a>

- La fidélité de l'aperçu par rapport au dashboard réel.
- L'effet de chaque réglage enregistré sur le dashboard dans SimHub (couleur, titre, source, taille, visibilité).
- Les thèmes et la liste des éléments colorés par chaque rôle (« Voir les zones »).
- Les fenêtres de choix de fichier (import, export, image).
- Le réglage par profil de voiture.
- La désactivation d'un écran de la rotation.

## Boutons <a id="page-buttons"></a>

### À quoi sert cette page <a id="buttons-role"></a>

La page Boutons dit ce que fait chaque bouton de ton volant.
La règle est « un écran = un bouton ».
Chaque écran de la rotation a sa ligne, et tu y associes un bouton de ton volant.

### Ce que tu vois <a id="buttons-voir"></a>

![Capture d'écran de la page Boutons : un écran = un bouton, actions globales et état en direct](../img/buttons-ok-fr.png)

*Capture d'écran de la page Boutons, prise sur le banc d'essai hors SimHub. Les noms de boutons sont des exemples ; les associations ne sont pas prouvées.*

| Zone | Contenu |
|---|---|
| « Un écran = un bouton » | Une ligne par écran (Course, Relatif) : appui court, appui long et « Bouton dans SimHub » |
| « Actions globales » | « Écran suivant », « Écran précédent », « Menu », « Fermer l'alerte affichée », « Retour à l'écran maître » |
| « Navigation dans le menu » | Haut, bas, gauche, droite, valider, retour. Le menu n'a pas encore d'écran sur le dashboard : son état est publié, rien n'est dessiné |
| « État en direct » | « Écran courant », « Dernière action reçue » et « Menu » |
| « Appui long » | Un interrupteur et un délai |
| « Options » | « Un seul bouton qui fait défiler les écrans » et « Écran maître » |

### Associer un bouton <a id="buttons-associer"></a>

L'association se fait dans SimHub.
Chaque ligne indique le nom de l'action à choisir.

1. Dans SimHub, ouvre « Controls and events ».
2. Choisis le bouton de ton volant, puis l'action Ambitious voulue. Son nom est indiqué sur la ligne.
3. Pour une touche du clavier, active d'abord les contrôles clavier : ils sont désactivés par défaut dans SimHub.
4. Reviens sur cette page. L'écran courant et la dernière action suivent chaque appui.
5. Si SimHub ne voit pas ton volant, branche-le, puis vérifie-le dans « Devices ».

Le bouton « Comment faire » du bandeau ouvre cette aide dans le plugin.

### Les boutons <a id="buttons-boutons"></a>

| Bouton ou réglage | Ce qu'il fait | Statut |
|---|---|---|
| Liste « Appui court » d'une ligne | Choisit l'action de l'appui court. Par exemple « Aller à l'écran Course » | À prouver en recette |
| Liste « Appui long » d'une ligne | Choisit l'action de l'appui long. Elle reste grisée sur « Aucune action » tant que l'appui long est désactivé | À prouver en recette |
| Contrôle « Bouton dans SimHub » | Montre le bouton du volant associé à l'action. Il porte le nom de l'action à associer | À prouver en recette |
| « Activer l'appui long » | Active l'appui long. Désactivé par défaut : l'appui court agit alors tout de suite. Activé, l'appui court agit au relâchement du bouton | À prouver en recette |
| « −50 ms » / « +50 ms » | Raccourcit ou allonge le délai de l'appui long. Au-delà de ce délai, l'appui est long. Le délai va de 300 à 800 ms | À prouver en recette |
| « Un seul bouton qui fait défiler les écrans » | Appui court : écran suivant. Appui long : retour à l'écran maître. Ne concerne que la ligne « Écran suivant » | À prouver en recette |
| « Écran maître » | Choisit l'écran atteint par « Retour à l'écran maître » | À prouver en recette |
| « Comment faire » | Ouvre l'aide en 5 étapes. « Fermer l'aide » la referme | À prouver en recette |
| « Ouvrir le Studio » | Apparaît quand aucun écran de la rotation n'est activé | À prouver en recette |
| « Réessayer » | Retente l'enregistrement après une erreur | À prouver en recette |

### Les états <a id="buttons-etats"></a>

| Message | Ce que ça veut dire |
|---|---|
| « Aucun appui de bouton reçu pour l'instant » | Rien n'est encore associé, ou le bouton n'a pas été pressé. Ouvre l'aide |
| « Associe les boutons dans SimHub » | Le contrôle d'association n'est pas disponible ici. Associe le bouton dans « Controls and events » avec le nom d'action indiqué |
| « Appui long indisponible » | SimHub n'a pas accepté les entrées appui et relâchement, ou cette version de SimHub ne le permet pas. L'appui court agit à l'appui |
| « SimHub n'a pas tout accepté » | SimHub a refusé d'enregistrer des actions. Le détail est dans le journal |
| « Active l'appui long » | Avec l'option « un seul bouton », l'appui long ramène à l'écran maître : active-le |
| « Aucun écran de la rotation n'est activé » | Sans écran actif, aucun bouton ne peut changer d'écran. Active un écran dans le Studio |
| « Réglages non enregistrés » | Disque plein, accès refusé ou erreur. Tes changements restent actifs jusqu'à la fermeture de SimHub |
| « Initialisation impossible » | Cette partie du plugin n'a pas pu démarrer |

### À prouver en recette <a id="buttons-recette"></a>

Tout mappage de bouton est une hypothèse non prouvée.

- L'enregistrement des actions et des entrées dans SimHub.
- Le contrôle d'association créé dans le plugin.
- L'appui court et l'appui long sur un vrai volant.
- L'option « un seul bouton ».
- Le suivi de l'écran courant sur la page.
- Ce que le dashboard affiche en réponse : à prouver en recette.
- Le menu : son état est publié, mais rien n'est dessiné sur le dashboard.

## Véhicule <a id="page-vehicle"></a>

### À quoi sert cette page <a id="vehicle-role"></a>

La page Véhicule montre la voiture détectée.
Elle gère aussi les profils et les règles.
Une règle associe une voiture à un profil.

### Ce que tu vois <a id="vehicle-voir"></a>

![Capture d'écran de la page Véhicule : profils par classe et règles d'association](../img/vehicle-ok-fr.png)

*Capture d'écran de la page Véhicule, prise sur le banc d'essai hors SimHub. Le catalogue est un exemple, avec une voiture synthétique.*

| Zone | Contenu |
|---|---|
| En haut | « Jeu », « Voiture », « Classe », « Profil appliqué » et une étiquette d'état |
| « Capacités de la voiture » | Hybride, ABS, Antipatinage, Régénération, Boost : « Oui », « Non » ou « Inconnu » |
| À gauche : « Profils » | La liste des profils (« Par défaut » et les tiens). L'étiquette « Actif » marque le profil appliqué. « Repli » marque le profil des voitures sans règle |
| À droite : « Associer une voiture à un profil » | Le tableau des règles |
| En bas : « Testeur de règle » | Un champ pour tester un nom de voiture |

Les capacités restent « Inconnu » tant qu'elles ne sont pas mesurées.
Un « Inconnu » ne masque rien sur le dashboard.

### Les règles <a id="vehicle-regles"></a>

Un profil regroupe des réglages pour une famille de voitures.
Une règle dit : « si la voiture correspond à ce motif, utilise ce profil ».

- Le tableau a quatre colonnes : numéro, « Motif », « Correspond à », « Profil ».
- Le motif porte sur le nom de la voiture, sa classe ou son identifiant.
- Les jokers sont : `*` remplace plusieurs caractères, `?` en remplace un.
- La règle la plus haute de la liste gagne.
- L'étiquette « Appliquée » marque la règle qui gagne pour la voiture actuelle.
- Une règle masquée par une règle plus haute le dit : « Masquée par la règle n : elle ne gagnera jamais ».
- Pour la classe, écris hypercar, lmp2, lmgt3 ou unknown.
- Une voiture qu'aucune règle ne reconnaît utilise le profil par défaut.
- Le catalogue de voitures embarqué est très court. Toute autre voiture est classée « Inconnue ».

### Les boutons <a id="vehicle-boutons"></a>

| Bouton | Ce qu'il fait | Statut |
|---|---|---|
| « Nouveau profil » | Crée un profil. Tu choisis son nom | À prouver en recette |
| « Renommer » | Renomme le profil choisi. Le profil « Par défaut » ne peut être ni renommé ni supprimé | À prouver en recette |
| « Dupliquer » | Crée une copie du profil, avec le nom que tu donnes | À prouver en recette |
| « Réinitialiser » | Remet le profil à son état d'origine, après confirmation | À prouver en recette |
| « Supprimer » | Supprime le profil, après confirmation. Les règles qui y mènent sont retirées | À prouver en recette |
| « Utiliser par défaut » | Ce profil s'applique aux voitures qu'aucune règle ne reconnaît | À prouver en recette |
| « Ajouter une règle » / « Créer une règle » | Ouvre le formulaire d'une règle : « Champ », « Motif », « Profil ». La nouvelle règle est ajoutée en haut | À prouver en recette |
| Flèches haut et bas d'une règle | Monte ou descend la règle. L'ordre décide qui gagne | À prouver en recette |
| Crayon d'une règle | Modifie la règle | À prouver en recette |
| Corbeille d'une règle | Supprime la règle | À prouver en recette |
| « Importer des règles » | Remplace tes règles par celles d'un fichier, après une copie de sécurité et une confirmation | À prouver en recette |
| « Exporter les règles » | Écrit tes règles dans un fichier. Le nom proposé est `regles-ambitious.ambitious-rules.json` | À prouver en recette |
| « Remettre les règles d'origine » | Remplace tes règles par celles d'origine, après confirmation | À prouver en recette |
| Champ « Nom de la voiture à tester » | Montre quelle règle gagne pour ce nom, ou « Aucune règle : profil … » | À prouver en recette |
| « Enregistrer », « Annuler », « Confirmer », « Fermer », « Réessayer » | Valident, abandonnent ou ferment une opération | À prouver en recette |

### Les états <a id="vehicle-etats"></a>

| État | Ce que ça veut dire |
|---|---|
| « En attente du jeu » | Lance Le Mans Ultimate : la voiture et son profil apparaîtront ici |
| « Détectée » | La voiture est lue |
| « Classe inconnue : profil neutre » | La voiture n'est dans aucune classe connue |
| « Cette voiture n'est dans aucune règle » | Elle utilise le profil par défaut. Crée une règle, par exemple avec son nom ou sa classe |
| « Aucune règle » | Sans règle, toutes les voitures utilisent le profil par défaut |
| « Modifications désactivées » | Les profils viennent d'une version plus récente : ils sont en lecture seule. Mets le plugin à jour pour les modifier |
| Fichier de profils abîmé | Il est mis de côté et remplacé par les valeurs d'origine. Le plugin le dit |
| Profils illisibles | Droits ou fichier verrouillé : les valeurs d'origine sont utilisées et rien n'est enregistré |
| Nombre maximal atteint | Le plugin limite le nombre de profils et de règles. Il affiche la limite |
| « Impossible de terminer » / « C'est fait » | Résultat d'une opération |

### À prouver en recette <a id="vehicle-recette"></a>

- La détection du jeu, de la voiture et de la classe dans SimHub.
- Les classes : le catalogue livré ne contient qu'une voiture mesurée, de classe Hypercar. Les classes LMP2 et LMGT3 sont « à prouver en recette ». Les voitures réelles de ces classes sortent « Inconnue » avec le catalogue livré.
- Les capacités de la voiture : aucune n'est mesurée.
- Le masquage d'éléments du dashboard selon les capacités de la voiture.
- L'effet d'un profil sur le dashboard.
- Les fenêtres de choix de fichier (import, export).

## Installation <a id="page-install"></a>

### À quoi sert cette page <a id="install-role"></a>

La section Installation de Réglages (page Installation dans les versions précédentes) installe le dashboard dans SimHub.
Elle vérifie aussi ce dont il dépend : SimHub et le plugin LMU_NeoRedPlugin.
Elle garde des copies de sauvegarde avant toute opération qui remplace des fichiers.

### Ce que tu vois <a id="install-voir"></a>

![Capture d'écran de la page Installation : dashboard non installé, bouton Installer, dépendance absente](../img/install-absent-fr.png)

*Capture d'écran de la page Installation, prise sur le banc d'essai hors SimHub. Le dashboard n'est pas installé et la dépendance est absente : c'est un exemple simulé.*

![Capture d'écran de la page Installation : dashboard conforme, dépendance détectée](../img/install-current-fr.png)

*Capture d'écran de la page Installation, prise sur le banc d'essai hors SimHub. Données simulées : la version de la dépendance est fictive.*

| Colonne | Contenu |
|---|---|
| À gauche : « Dashboard » | La carte « Ambitious Dashboard » avec son étiquette d'état, sa description, « Emplacement » (`DashTemplates\Ambitious Dashboard` suivi du numéro de version) et « Fichiers vérifiés » |
| À droite : « Dépendances » | La carte « NEORED LMU DATA PLUGIN » (Absent, Présent, Version insuffisante, Inconnu ; auteur Haagel et page officielle ; anciens fichiers signalés) et la carte « SimHub » (Compatible ou À vérifier, version détectée, dossier `DashTemplates`, test d'écriture) |

### Les boutons <a id="install-boutons"></a>

| Bouton | Quand | Ce qu'il fait | Statut |
|---|---|---|---|
| « Installer » | Dashboard non installé | Demande une confirmation, puis copie le dashboard dans `DashTemplates`. Rien n'est supprimé ni écrasé | À prouver en recette |
| « Mettre à jour » | Version obsolète | Installe la nouvelle version à côté. Tes anciennes versions et leurs retouches restent en place | À prouver en recette |
| « Réparer » | Dashboard conforme ou corrompu | Remplace les fichiers par l'original. Pour un dashboard conforme, ta version actuelle est d'abord copiée dans les sauvegardes | À prouver en recette |
| « Réparer (garde une copie) » | Dashboard modifié | Garde une copie datée de ta version, puis restaure l'original | À prouver en recette |
| « Garder ma version » | Dashboard modifié | Garde ta version retouchée. Le plugin ne te prévient plus tant que tu ne la modifies pas | À prouver en recette |
| « Archiver les anciennes versions » | Anciennes versions présentes | Copie les anciennes versions dans les sauvegardes (copie vérifiée), puis les retire de `DashTemplates`. La version actuelle n'est pas touchée | À prouver en recette |
| « Désinstaller » | Dashboard conforme | Copie chaque dossier « Ambitious Dashboard » dans les sauvegardes, puis le retire. Ton profil et ton journal ne sont pas touchés | À prouver en recette |
| « Ouvrir dans SimHub » | Dashboard absent, obsolète, droits refusés ou dossier introuvable | Demande à SimHub d'ouvrir le fichier du dashboard. Si rien n'apparaît, utilise « Importer » dans Dash Studio avec ce fichier | À prouver en recette |
| « Ouvrir le dossier » | Selon l'état | Ouvre un dossier : celui des dashboards de SimHub (`DashTemplates`), ou celui du fichier à importer | À prouver en recette |
| « Ouvrir le dossier des sauvegardes » | Après une opération | Ouvre le dossier des copies datées | À prouver en recette |
| « Affecter à l'appareil » | Dashboard conforme | Affiche l'aide en 4 étapes. Voir ci-dessous | À prouver en recette |
| « Vérifier » | État non vérifié, ou carte de dépendance | Relit l'état du dashboard, de SimHub ou de la dépendance | À prouver en recette |
| « Confirmer » / « Annuler » | Après un bouton qui change des fichiers | Lance ou abandonne l'opération | À prouver en recette |
| « Installer la version fournie » / « Mettre à jour avec la version fournie » | La version fournie est là, la dépendance absente ou trop ancienne | Pose une question, puis copie le fichier (absent) ou le remplace quand tu fermes SimHub (trop ancien) | À prouver en recette |
| « Page officielle » | Carte de la dépendance | Ouvre la page de son auteur dans ton navigateur | À prouver en recette |
| « Comment l'installer » | Dépendance absente | Affiche l'aide en 4 étapes pour installer le plugin à la main | À prouver en recette |
| « Ouvrir le dossier SimHub » | Dépendance absente | Ouvre le dossier de SimHub, où copier le fichier | À prouver en recette |
| « Voir les détails » | Sur l'Accueil | Ouvre cette page | À prouver en recette |

Le plugin ne télécharge jamais la dépendance. L'installeur inclut la version fournie.

### Affecter le dashboard à l'appareil <a id="install-affecter"></a>

Le plugin ne peut pas affecter le dashboard à ta place.
Il affiche l'aide : « Affecter le dashboard à ton appareil ».
Elle a 4 étapes, qui se font dans l'écran « Devices » de SimHub.
Les étapes sont indicatives : l'écran peut varier selon ton appareil.
Elles sont reprises dans [Première configuration](03-premiere-configuration.md#config-affecter).

### Les états <a id="install-etats"></a>

| Étiquette du dashboard | Ce que ça veut dire |
|---|---|
| « Non installé » | Le dashboard n'est pas encore dans SimHub |
| « Conforme » | Installé dans `DashTemplates`, identique à la version du plugin |
| « Obsolète » | Une version plus ancienne est installée. La nouvelle est disponible |
| « Modifié » | Tu l'as retouché dans Dash Studio |
| « Corrompu » | Des fichiers manquent ou sont illisibles |
| « Non vérifié » | L'état n'a pas pu être lu. Clique sur « Vérifier » |
| « Archive invalide » | Le dashboard fourni avec le plugin est abîmé. Réinstalle le plugin |
| « Dossier introuvable » | SimHub n'a pas été détecté ou son dossier `DashTemplates` est introuvable |
| « Installation impossible » | Windows refuse l'écriture. Relance SimHub en administrateur, ou utilise « Ouvrir dans SimHub » |
| « Installation en cours » | La copie est en cours. Ne ferme pas SimHub |

Une ligne peut signaler une version plus récente déjà installée : rien n'est alors modifié.
Un message de fin d'opération résume le résultat.

### À prouver en recette <a id="install-recette"></a>

- L'installation, la mise à jour, la réparation, l'archivage et la désinstallation dans un vrai dossier `DashTemplates`.
- La détection de SimHub, de sa version et du droit d'écriture.
- La détection du plugin LMU_NeoRedPlugin et de sa version.
- L'apparition du dashboard dans SimHub sans redémarrage.
- Les étapes d'affectation à l'appareil : elles sont indicatives.
- L'ouverture du fichier du dashboard par SimHub (« Ouvrir dans SimHub »).

## Mises à jour <a id="page-updates"></a>

### À quoi sert cette page <a id="updates-role"></a>

La section Mises à jour de Réglages vérifie si une nouvelle version du plugin existe, puis l'installe si tu le décides. Une section « À propos » donne les crédits.
Rien ne s'installe sans ton accord.
Le détail est dans [Mises à jour](06-mises-a-jour.md#mises-a-jour).

### Ce que tu vois <a id="updates-voir"></a>

![Capture d'écran de la page Mises à jour : version installée, vérification manuelle et réglages](../img/updates-up-to-date-fr.png)

*Capture d'écran de la page Mises à jour, prise sur le banc d'essai hors SimHub. Données simulées : l'heure de vérification est un exemple, aucun appel réseau réel.*

![Capture d'écran de la page Mises à jour : une mise à jour simulée est proposée, rien ne s'installe sans accord](../img/updates-available-fr.png)

*Capture d'écran de la page Mises à jour, prise sur le banc d'essai hors SimHub. C'est une simulation : la version et les notes sont inventées. Ce n'est pas une publication réelle.*

| Zone | Contenu |
|---|---|
| À gauche : « Version installée » | La version, la dernière vérification, « Vérifier maintenant » |
| À gauche : « Réglages des mises à jour » | « Vérifier à l'ouverture du plugin », le canal « Stable » ou « Bêta », et une note sur la somme de contrôle |
| À droite | L'état (« À jour », ou la version proposée avec « Publiée le… » et ses notes), puis la section « Dépendances » |
| En haut | Un bandeau « Source locale de test », seulement quand la source locale d'essai est active |

La note de la page dit que les mises à jour GitHub exigent un manifeste signé et que les fichiers téléchargés sont vérifiés avec les empreintes de ce manifeste.

### Les boutons <a id="updates-boutons"></a>

| Bouton | Ce qu'il fait | Statut |
|---|---|---|
| « Vérifier maintenant » | Cherche une nouvelle version tout de suite. Ignore le délai de 24 heures et l'interrupteur d'ouverture | À prouver en recette |
| « Vérifier à l'ouverture du plugin » | Interrupteur. Actif, le plugin vérifie à l'ouverture de la page, au plus une fois toutes les 24 heures | À prouver en recette |
| « Stable » / « Bêta » | Choisit le canal. Tant qu'aucune bêta n'est proposée dans le manifeste, la page le dit (« Aucune version bêta n'est publiée ») et affiche le résultat du canal stable. Les préversions de la page des versions se téléchargent à la main | À prouver en recette |
| « Télécharger la mise à jour » | Télécharge les fichiers et vérifie leur somme de contrôle (SHA-256) | À prouver en recette |
| « Annuler le téléchargement » | Arrête le téléchargement | À prouver en recette |
| « Fermer SimHub et installer » | Demande une confirmation, puis ferme SimHub, remplace les fichiers et relance SimHub | À prouver en recette |
| « Autoriser et installer » | Apparaît quand le dossier demande les droits d'administrateur. Windows demande ton autorisation | À prouver en recette |
| « Télécharger l'installeur » / « Ouvrir l'installeur » | Variante avec l'installeur de la version, dans sa propre fenêtre. Ferme SimHub avant de le lancer | À prouver en recette |
| « Installer le dashboard » | Installe le dashboard de la version. Une copie de secours de l'ancien est faite d'abord | À prouver en recette |
| « Retour à la version précédente » | Remet la version précédente du plugin, gardée sur ce PC | À prouver en recette |
| « Remettre la version précédente » | Apparaît après une mise à jour interrompue | À prouver en recette |
| « Confirmer » / « Annuler » | Valide ou abandonne l'étape qui change des fichiers | À prouver en recette |
| « Ouvrir le dossier des copies » | Ouvre le dossier des copies de secours | À prouver en recette |
| « Ouvrir la page de la version » | Ouvre la page de la version dans ton navigateur | À prouver en recette |
| « Réessayer », « Fermer » | Relance la vérification, ou ferme un message | À prouver en recette |

### Le déroulement d'une mise à jour <a id="updates-deroulement"></a>

1. Clique sur « Vérifier maintenant », ou ouvre la page.
2. Si une version est proposée, lis ses notes.
3. Clique sur « Télécharger la mise à jour ». Une barre montre l'avancement. La somme de contrôle est vérifiée à la fin.
4. Quand la page dit « Prête à installer », clique sur « Fermer SimHub et installer ».
5. Enregistre d'abord ce que tu fais dans SimHub, puis clique sur « Confirmer ».
6. SimHub se ferme, AmbitiousUpdater affiche la progression et remplace les fichiers, puis SimHub redémarre tout seul.
7. Le plugin attend que la nouvelle version démarre correctement. Si le démarrage échoue, la version précédente est remise automatiquement.
8. La carte « Dernière mise à jour » donne le résultat.

Tes profils et tes réglages du plugin ne sont pas touchés.
La mise à jour archive les anciennes versions officielles vérifiées du dashboard. Après une mise à jour du dashboard, vérifie le dashboard affecté à ton appareil dans SimHub : il faudra peut-être le sélectionner de nouveau.

### Revenir à la version précédente <a id="updates-retour"></a>

« Retour à la version précédente » est possible sans connexion.
SimHub se ferme, puis redémarre.
Le retour peut restaurer les fichiers sauvegardés du plugin et du dashboard : la page propose « Restaure le plugin et les dashboards sauvegardés au passage de la version … » quand une sauvegarde du dashboard existe.
Sinon, seuls les fichiers du plugin sont remis, et tu remets le dashboard qui correspond depuis la section Installation.

### Les états <a id="updates-etats"></a>

| Étiquette | Ce que ça veut dire |
|---|---|
| « Pas encore vérifié » | Aucune vérification n'a été faite. Utilise « Vérifier maintenant » |
| « Vérification » | Recherche d'une nouvelle version |
| « À jour » | Tu as la dernière version du canal choisi |
| « Mise à jour disponible » | Une nouvelle version est disponible. Rien n'est téléchargé tant que tu n'as pas accepté |
| « Téléchargement » | Téléchargement et vérification des fichiers |
| « Fichier vérifié » | Le fichier correspond à la somme de contrôle publiée |
| « Prête à installer » | Les fichiers sont téléchargés et vérifiés. Rien n'est installé avant ta confirmation |
| « En attente de SimHub » | SimHub va se fermer, puis se relance tout seul |
| « Terminé » | La nouvelle version a démarré correctement |
| « Échec, version précédente restaurée » | La mise à jour a échoué et la version précédente est revenue |
| « Reprise nécessaire » | Une mise à jour précédente est inachevée. Remets d'abord la version précédente |
| « Hors ligne » | Pas de connexion. Vérifie ton réseau, puis réessaie |
| « SimHub trop ancien » | Cette version demande une version de SimHub plus récente. Mets SimHub à jour |
| « Erreur » | Un incident est survenu. Rien n'a été modifié |

La mise à jour est refusée dans ces cas :

- le fichier ne correspond pas à la somme de contrôle ou à la taille publiées : il est supprimé ;
- la version est plus ancienne que celle que tu as déjà ou que tu as déjà vue ;
- l'adresse n'est pas une adresse de mise à jour autorisée.

Un bandeau « Source locale de test » signale que les mises à jour viennent d'un dossier de test de ce PC, pas de GitHub.
Ne l'utilise pas en dehors des essais.

### À prouver en recette <a id="updates-recette"></a>

La détection, AmbitiousUpdater, le remplacement du dashboard et le retour arrière de la 0.4.2 ont été essayés par le mainteneur dans SimHub. La vérification sur une version stable réellement publiée se fait après la publication de la 0.4.2.

- La vérification auprès de GitHub et le téléchargement.
- La fermeture, le remplacement des fichiers et la relance de SimHub.
- Le retour automatique à la version précédente en cas d'échec.
- Les droits d'administrateur et « Autoriser et installer ».
- Le retour à la version précédente.
- Le canal bêta : le manifeste publié ne contient pas de canal bêta ; les préversions se téléchargent à la main.

## Réglages <a id="page-settings"></a>

### À quoi sert cette page <a id="settings-etat"></a>

La page Réglages regroupe les sections du plugin qui ne servent pas tous les jours. Les sections sont à gauche, leur contenu à droite.

| Section | Contenu |
|---|---|
| Installation | Installer, réparer ou désinstaller le dashboard et vérifier ce dont il dépend : voir [Installation](#page-install) |
| Mises à jour | Vérifier et installer une nouvelle version, revenir en arrière, choisir le canal, et la section « À propos » avec les crédits : voir [Mises à jour](#page-updates) |
| Langues | La langue de l'interface suit celle de SimHub. Le français de France affiche l'interface en français ; toutes les autres langues l'affichent en anglais. Cette section est en lecture seule : tu changes la langue dans SimHub, et le plugin rafraîchit l'interface sans redémarrer |
| Développeur | Outils d'essai. Cette section est masquée tant que tu ne l'actives pas |

### Le mode développeur <a id="settings-developpeur"></a>

Pour l'activer, clique rapidement neuf fois sur le numéro de version, puis confirme (« Activer le mode développeur ? »). Il ajoute des outils d'essai : le plugin propose des preuves à lancer, avec leurs résultats et leur export. Il reste actif jusqu'à la fermeture du plugin. Tu n'en as pas besoin pour utiliser le dashboard.

### Où est la langue <a id="settings-langue"></a>

Ouvre Réglages, section Langues. La page indique la langue détectée dans SimHub. Voir aussi [Première configuration](03-premiere-configuration.md#config-langue).
