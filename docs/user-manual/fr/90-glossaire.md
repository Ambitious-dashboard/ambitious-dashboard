# Glossaire <a id="glossaire"></a>

Ce glossaire explique les mots du produit et du sim racing, avec leur équivalent anglais, et quelques termes techniques. C'est le seul chapitre du manuel où le jargon est employé sans détour. Les autres chapitres renvoient ici.

## Termes du produit <a id="glossaire-produit"></a>

- **Accent** (*Accent*) : la couleur de la palette qui sert aux contours et aux mises en avant.
- **Affectation à l'appareil** (*assignment to the device*) : le choix, dans SimHub, du dashboard à afficher sur ton écran ou ton volant. Elle est à refaire après une mise à jour du dashboard, car le nom du dossier porte le numéro de version.
- **Aperçu dessiné** (*drawn preview*) : l'image d'un écran du dashboard que le Studio dessine avec des valeurs d'exemple. Ce n'est pas une capture du volant.
- **Assistant de mise à jour** (*update assistant*) : le petit programme fourni avec le plugin qui remplace les fichiers du plugin pendant une mise à jour, garde une copie de secours et remet l'ancienne version si la nouvelle ne démarre pas.
- **Banc d'essai** (*test bench*) : le programme qui affiche l'interface du plugin hors de SimHub, avec des données d'exemple. La capture de l'assistant en vient.
- **Brouillon** (*draft*) : la copie de sécurité de tes modifications du Studio non enregistrées, proposée à la réouverture.
- **Canal** (*channel*) : Stable ou Bêta. Les préversions bêta se téléchargent à la main sur la page des versions.
- **Catalogue embarqué** (*embedded catalogue*) : la liste des voitures connues du plugin, fournie avec lui. Elle ne contient qu'une voiture mesurée à ce jour.
- **Dashboard** (*dashboard*) : l'affichage destiné à ton écran ou à ton volant, installé dans SimHub à la résolution de cet écran.
- **DashTemplates** : le dossier de SimHub où sont rangés les dashboards installés.
- **Dash Studio** : l'éditeur de dashboards intégré à SimHub. À ne pas confondre avec le Studio du plugin.
- **Dépendance** (*dependency*) : un autre plugin dont Ambitious Dashboard a besoin ; ici, NeoRed.
- **Écran maître** (*master screen*) : l'écran principal auquel un appui long peut ramener (Course par défaut).
- **NeoRed** : le plugin de SimHub, œuvre de Haagel, qui fournit au dashboard les données de Le Mans Ultimate.
- **Profil de classe** (*class profile*) : un jeu de réglages du dashboard pour une famille de voitures (Hypercar, LMP2…). « Par défaut » sert quand aucune règle ne reconnaît la voiture.
- **Règle d'association** (*matching rule*) : une règle de la page Voitures qui relie une voiture (par son nom, sa classe ou son identifiant) à un profil. La première règle qui correspond gagne.
- **Palette** (*palette*) : les couleurs communes du dashboard (principale, secondaire, accent, fond des tuiles, texte, texte secondaire).
- **Rotation** (*rotation*) : l'ensemble des écrans principaux que les boutons font défiler (Course et Relatif).
- **Somme de contrôle** (*checksum*, SHA-256) : une empreinte calculée sur un fichier. Elle sert à vérifier qu'un téléchargement est intact. Elle ne prouve pas qui l'a publié.
- **Source de la valeur** (*value source*) : la donnée qu'une tuile ou une valeur affiche, choisie dans une liste compatible.
- **Source locale de test** (*local test source*) : un mode réservé aux essais, où les mises à jour viennent d'un dossier du PC et non de GitHub. Un bandeau le signale.
- **Studio** : l'onglet du plugin où l'on règle l'apparence du dashboard.
- **Thème** (*theme*) : un ensemble de couleurs appliqué d'un coup : Ambitious original, Endurance nuit, Contraste élevé, Graphite.
- **Tuile** (*tile*) : un bloc du dashboard qui affiche une valeur avec un titre (par exemple l'antipatinage).
- **Volant** (*wheel*) : dans le plugin, un écran de volant déclaré avec sa résolution ; chaque volant a ses profils.
- **Zone** (*zone*) : une partie du dashboard (colonne, bloc central, ligne du bas, barre du haut) où l'on choisit un widget.

## Termes du sim racing <a id="glossaire-sim"></a>

- **BB** (*brake bias*, répartition de freinage) : la répartition de la force de freinage entre l'avant et l'arrière, réglable en cabine.
- **Bilan du tour** (*lap review*) : l'écran qui résume le tour qui vient d'être terminé.
- **Cartographie moteur, MAP** (*engine map*) : le mode de fonctionnement du moteur choisi en cabine.
- **Delta** (*delta*, écart) : l'écart de temps par rapport à une référence, par exemple ton meilleur tour.
- **Drapeaux** (*flags*) : les signaux de piste : bleu, jaune, rouge, vert, à damier, et la neutralisation de la course (*full course yellow*).
- **Hybride** (*hybrid*) : une voiture avec un moteur électrique et une batterie, en plus du moteur thermique.
- **Hypercar, LMP2, LMGT3** : les classes de voitures de Le Mans Ultimate. Le plugin reconnaît la classe pour choisir un profil ; cette reconnaissance est à prouver en recette.
- **Le Mans Ultimate, LMU** : le jeu pour lequel le dashboard est conçu.
- **Lever de pied** (*lift and coast*) : lever l'accélérateur avant le freinage pour économiser du carburant ou de l'énergie. Un écran d'alerte porte ce nom.
- **Limiteur de vitesse aux stands** (*pit limiter*) : le dispositif qui plafonne la vitesse dans la voie des stands.
- **REGEN** (*regeneration*, régénération) : la récupération d'énergie au freinage sur une voiture hybride.
- **Relatif** (*Relative*) : l'écran qui montre les voitures proches de la tienne et leurs écarts.
- **TC** (*traction control*, antipatinage) : le dispositif qui limite le patinage des roues motrices. **TC CUT** : la coupure d'antipatinage.
- **Tour estimé** (*estimated lap*) : le temps de tour prévu d'après le tour en cours.

## Termes techniques <a id="glossaire-technique"></a>

- **Fichier JSON** (*JSON file*) : un fichier texte structuré. Les profils exportés (`.ambitious-profile.json`) et les listes de règles (`.ambitious-rules.json`) en sont.
- **Formule NCalc** (*NCalc formula*) : le langage de formules des dashboards de SimHub, qui lit les propriétés pour afficher les valeurs.
- **Hexadécimal, #RRGGBB** (*hexadecimal*) : la façon d'écrire une couleur avec six chiffres ou lettres (de 0 à 9 et de A à F) : rouge, vert, bleu. Avec huit caractères, #AARRGGBB, les deux premiers donnent la transparence.
- **Journal** (*log*) : le fichier où le plugin note ce qui se passe, sous `logs\` dans le dossier de données.
- **Propriété** (*property*) : une valeur que le plugin publie dans SimHub pour que le dashboard la lise.
- **Droits d'administrateur, élévation** (*administrator rights, elevation*) : l'autorisation que Windows demande pour écrire dans un dossier protégé.
- **Version publiée** (*release*) : une version du plugin mise en ligne sur le dépôt public, avec ses fichiers et sa somme de contrôle.
- **Ticket** (*issue*) : un message ouvert sur le dépôt public pour signaler un problème.
- **Pull request** : une proposition de modification du code. Elle n'est pas possible ici : le code n'est pas public.
