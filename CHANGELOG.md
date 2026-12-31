# Journal des modifications / Changelog <a id="changelog"></a>

## Français <a id="fr"></a>

Ce fichier liste les changements qui comptent pour un pilote. Les versions publiées sont listées d'abord, de la plus récente à la plus ancienne ; la série 0.3, antérieure, est conservée plus bas. Les notes complètes de chaque version sont sur la [page des versions](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases).

### Versions publiées <a id="publiees"></a>

#### 0.5.4 <a id="v054"></a>

- **Carburant** : calcul plus fiable (litres et énergie virtuelle), page plus lisible, avertissement si un tour de plus ne passerait pas.
- **Bloc central** : cinq styles au choix, fonctions intégrées, trois apparences de batterie ; écart et secteurs dans Lap times. L'**Ancien modèle** de la 0.5.3 reste disponible.
- **Thèmes** : contours, fonds de tuile et menu suivent le thème ; bouton « Mettre à jour le thème ». **Lap review** lisible avec tous les thèmes, style et apparence au choix.
- **Voitures** : les règles par défaut reconnaissent les classes GT3 et NASCAR ; « Restore the original rules » les remet si tu avais modifié les tiennes.
- **Alertes** : durée d'affichage réglable (3 s par défaut), fond noir pour le style Contour, textes coupés proprement, drapeaux sans débordement. La police Roboto Condensed s'installe toute seule.
- **Barres** : barre du haut plus grande, widgets à déplacer, ajouter ou retirer. **Volants** renommables ; menus Commandes et Affichage.
- **Assistant** : nom et numéro du pilote. **Import d'un profil** : une confirmation, dashboard installé avec.
- **Mises à jour** : bêtas proposées sur le canal Bêta ; Windows affiche la bonne version.
- Le dashboard prend le numéro du plugin (0.5.4).

#### 0.5.3 <a id="v053"></a>

- **Barres composables** : choisis les widgets du haut et du bas, clique sur une tuile pour changer son contenu, ses couleurs et sa taille. Nouvelle disposition Classic par défaut (l'ancienne devient Alternative).
- **Studio** : plus d'onglet Identity, un clic sur le nom, le numéro ou le logo les modifie. Tailles de texte en pixels. Catégorie NASCAR reconnue.
- **Assistant de démarrage** : importer un profil ou créer son look, le dashboard s'installe seul.
- **Installeur et désinstalleur refaits** : garder ou supprimer tes données.
- **Corrections** : Pneus, barre du haut, Pit limiter et écran Race plus lisibles.
- Le dashboard prend le numéro du plugin (0.5.3). L'import depuis Studio > Profiles peut être incomplet : importe depuis l'assistant.

#### 0.5.2 <a id="v052"></a>

- **Ambitious Menu** : vraies valeurs de LMU ; sur Pitstop, tu règles énergie virtuelle, fuel ratio, pneus, aéro, pressions, conduits, freins et réparations depuis le volant. Electronics reste en lecture seule.
- **Plugin mémoire partagée de LMU** : l'assistant l'installe et l'active après confirmation. Page Installation : une carte par élément.
- **Dashboard** : disposition Centre compact, tuiles réglables (libellé, couleurs, fond, contour), widget Pneus en cinq styles, style d'alerte Contour, six drapeaux refaits, fond d'écran par écran, palette sur tous les écrans, Mes thèmes, profil de classe dans l'en-tête avec Synchro avec Default.
- **Updater** : AmbitiousUpdater force la fermeture de SimHub quand elle ne se fait pas seule.
- Le dashboard prend le numéro du plugin (0.5.2). Seul le 854×480 a été essayé sur un volant ; la mise à jour réelle depuis la 0.5.1 n'a pas été essayée.

#### 0.5.1 <a id="v051"></a>

- **Boutons** : un bouton mappé sur Course, Relatif, écran suivant, précédent ou maître change enfin l'écran affiché sur le volant (le défaut datait de la 0.4.2).
- **Page Boutons refaite**.
- **À propos et signalement** : Réglages → À propos, et un bouton qui ouvre la page « nouvelle anomalie » de GitHub avec un texte prérempli, sans rien envoyer à ta place. Lien « Soutenir le projet » facultatif.
- **Reset** : Réglages → Reset remet Ambitious Dashboard à l'état d'usine, avec sauvegarde automatique.
- Le dashboard prend le numéro du plugin (0.5.1).
- Seul le 854×480 a été essayé sur un volant ; la mise à jour réelle depuis la 0.5.0 n'a pas été essayée.

#### 0.5.0 <a id="v050"></a>

- **Assistant de configuration** en quatre étapes, à la place de l'Accueil ; plusieurs volants possibles.
- **Un dashboard par résolution** : 800×480, 854×480 (l'ancien 850×480 est corrigé), 1024×600, 1280×400, 480×480, 800×800.
- **Nouveau Studio** : widget au choix par zone, barre du haut composable, apparence des zones, propriétés au clic, aperçu à la résolution du volant, Défaire et Refaire.
- **Alertes** : un seul écran au lieu de 16, six emplacements, activation et couleur par alerte, taille des textes, alerte de test ; le bilan de tour est une alerte.
- **Profils par volant**, avec « Copier vers », export et import du dashboard complet ; profils livrés Défaut, Hypercar, LMP2, LMP3, LMGT3, Nascar.
- L'onglet Véhicule devient **Voitures** ; l'option « écran dans la rotation » est retirée.
- Après une mise à jour depuis la 0.4.2, réinstalle le dashboard à ta résolution et réaffecte-le à l'écran.

Seul le 854×480 a été essayé sur un volant (voir les notes de la version).

#### 0.4.2 <a id="v042"></a>

- **Réglages** regroupe Installation, Mises à jour, Langues et Développeur. La langue suit SimHub.
- AmbitiousUpdater affiche la progression et pilote la mise à jour après confirmation. Le plugin authentifie le manifeste GitHub signé.
- La mise à jour archive les anciennes versions officielles vérifiées du dashboard. Vérifie ensuite son affectation au volant. Le retour peut restaurer les fichiers sauvegardés du plugin et du dashboard.
- La barre latérale SimHub affiche l'icône Ambitious.

#### 0.4.1 <a id="v041"></a>

- Dans **Réglages → Langue**, le champ affiche la langue active. Le plugin suit la langue configurée dans SimHub et rafraîchit l'interface sans redémarrage. Le français de France affiche l'interface en français ; les autres langues l'affichent en anglais.

#### 0.4.0 <a id="v040"></a>

- Accueil guidé pour installer le dashboard, vérifier les dépendances et personnaliser le profil.
- Studio avec aperçu du dashboard, sélection des éléments et réglages par écran, selon les capacités disponibles.
- Thèmes, palettes, fond et logo personnalisables. L'installeur fournit NeoRed LMU Data Plugin, par Haagel.

### Série 0.3 (historique) <a id="non-publie"></a>

Cette section décrit l'état de la 0.3 avant la 0.4 : la mention « à prouver en recette » vient de cette époque.

#### 0.3.0, version candidate <a id="v030"></a>

Corrigé en 0.3.0.14 : tes réglages (identité, logo, fonds, couleurs, libellés, écrans) arrivent de nouveau jusqu'au dashboard ; à prouver en recette. Depuis la 0.3.0.15, le nom, son affichage et le numéro se saisissent dans le Studio (écran de veille). Depuis la 0.3.0.16, les thèmes colorent aussi le décor qui restait figé.

Corrigé en 0.3.0.17, à prouver en recette :

- les interrupteurs ressemblent à ceux des maquettes ;
- sur l'Accueil, « Voir les instructions » ouvre l'Installation avec les étapes affichées ;
- un seul titre « Ambitious Dashboard » dans SimHub, sans les quatre pastilles ; la mise à jour s'annonce sur l'Accueil, et un point marque son onglet ;
- le logo de l'écran de veille se choisit, se place et se rétablit en cliquant dessus dans le Studio ;
- la version de SimHub est lue correctement (elle faisait refuser toutes les mises à jour) ;
- NeoRed LMU Data Plugin 1.6.1.3, par Haagel ([page officielle](https://community.lemansultimate.com/index.php?threads/simhub-plugin-dashboards-overlays-led-profiles-streamdeck-strategy-planner-and-more-last-update-26-06-2026-v1-6-1-3.7638/)), est proposé à la copie dans les versions d'essai ; il n'est pas redistribué publiquement sans l'accord écrit de son auteur.

Ce que la série 0.3 apporte, en langage pilote :

- **Une page dans SimHub, huit onglets** : Accueil, Studio, Boutons, Véhicule, Installation, Mises à jour, Diagnostic et Réglages. La page Réglages n'est pas réalisée dans cette version.
- **Ton profil de la série 0.2 est repris**, avec une copie de sauvegarde faite avant toute écriture.
- **Français et anglais** pour l'interface. La langue suit celle de Windows (anglais si Windows n'est ni en français ni en anglais), sans écran de choix ; à prouver en recette.
- **Installation du dashboard depuis le plugin**, avec l'état des dépendances et la sauvegarde des versions précédentes.
- **Détection de la voiture et de la classe**, profils par classe et règles d'association à une voiture, avec un testeur de règle.
- **Boutons : un écran = un bouton**, plus des actions globales et l'appui long. Les affectations aux boutons du volant sont des hypothèses non prouvées.
- **Studio** : aperçu dessiné du dashboard, palette de rôles pour habiller tout le dashboard aux couleurs de l'équipe, réglage d'un élément, thèmes, import et export.
- **Dashboard fixe 850×480** branché sur le plugin : écrans Course et Relatif, entre autres. Les liaisons restent à prouver en recette.
- **Mises à jour par GitHub** : vérification automatique toutes les 24 h ou à la demande, rien ne s'installe sans ton accord, retour arrière du plugin seul.
- **Plugin tiers NeoRed LMU Data Plugin**, par Haagel : détecté ; copie proposée dans les versions d'essai, sinon installation depuis sa page officielle.
- **Documentation en français et en anglais** : manuels, README, glossaire.

#### Limites connues de cette version candidate <a id="v030-limites"></a>

Ces limites sont celles de la série 0.3, qui n'a pas été publiée comme version stable. Les limites actuelles sont dans le README du dépôt public.

## English <a id="en"></a>

This file lists the changes that matter to a driver. Published versions come first, newest to oldest; the earlier 0.3 series is kept below. The full notes of each version are on the [releases page](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases).

### Published versions <a id="publiees-en"></a>

#### 0.5.4 <a id="v054-en"></a>

- **Fuel**: more reliable calculation (litres and virtual energy), easier to read, warning if one more lap would not be possible.
- **Central block**: five styles to choose from, built-in functions, three battery looks; gap and sectors in Lap times. The 0.5.3 **Legacy model** is still available.
- **Themes**: outlines, tile backgrounds and the menu follow the theme; "Update theme" button. **Lap review** easy to read with every theme, style and look of your choice.
- **Cars**: the default rules recognise the GT3 and NASCAR classes; “Restore the original rules” brings them back if you had changed yours.
- **Alerts**: adjustable display time (3 s by default), black background for the Contour style, long texts cut cleanly, flags no longer overflow. The Roboto Condensed font installs itself.
- **Bars**: larger top bar; move, add or remove widgets. **Wheels** can be renamed; Controls and Display menus.
- **Assistant**: driver name and number. **Profile import**: one confirmation, dashboard installed with it.
- **Updates**: betas offered on the Beta channel; Windows shows the right version.
- The dashboard takes the plugin's number (0.5.4).

#### 0.5.3 <a id="v053-en"></a>

- **Composable bars**: choose the top and bottom widgets, click a tile to change its content, colours and size. New Classic layout by default (the previous one becomes Alternative).
- **Studio**: no more Identity tab, one click on the name, number or logo edits them. Text sizes in pixels. NASCAR category recognised.
- **Startup assistant**: import a profile or create your look, and the dashboard installs itself.
- **New installer and uninstaller**: keep or delete your data.
- **Fixes**: Tyres, top bar, Pit limiter and Race screen are easier to read.
- The dashboard takes the plugin's number (0.5.3). Importing from Studio > Profiles may be incomplete: import from the assistant.

#### 0.5.2 <a id="v052-en"></a>

- **Ambitious Menu**: real LMU values; on Pitstop you change virtual energy, fuel ratio, tyres, aero, pressures, ducts, brakes and repairs from the wheel. Electronics stays read only.
- **LMU shared memory plugin**: the assistant installs and enables it after confirmation. Installation page: one card per element.
- **Dashboard**: Compact centre layout, editable tiles (label, colours, fill, contour), Tyres widget in five styles, Contour alert style, six flags redone, background per screen, palette on every screen, My themes, class profile in the header with Sync with Default.
- **Updater**: AmbitiousUpdater forces SimHub to close when it does not close by itself.
- The dashboard takes the plugin's number (0.5.2). Only 854×480 has been tried on a wheel; the real update from 0.5.1 has not been tried.

#### 0.5.1 <a id="v051-en"></a>

- **Buttons**: a button mapped to Race, Relative, next, previous or master screen finally changes the screen shown on the wheel (the defect dated from 0.4.2).
- **Buttons page redone**.
- **About and reporting**: Settings → About, and a button that opens GitHub's "new issue" page with prefilled text, sending nothing for you. Optional "Support the project" link.
- **Reset**: Settings → Reset returns Ambitious Dashboard to its factory state, with an automatic backup.
- The dashboard takes the plugin's number (0.5.1).
- Only 854×480 has been tried on a wheel; the real update from 0.5.0 has not been tried.

#### 0.5.0 <a id="v050-en"></a>

- **Setup assistant** in four steps, replacing Home; several wheels allowed.
- **One dashboard per resolution**: 800×480, 854×480 (the former 850×480 is corrected), 1024×600, 1280×400, 480×480, 800×800.
- **New Studio**: a widget of your choice per zone, composable top bar, zone looks, properties on click, preview in the wheel's resolution, Undo and Redo.
- **Alerts**: one screen instead of 16, six places, switch and colour per alert, text sizes, test alert; the lap review is an alert.
- **Profiles per wheel**, with “Copy to”, export and import of the whole dashboard; delivered profiles Default, Hypercar, LMP2, LMP3, LMGT3, Nascar.
- The Vehicle tab becomes **Car**; the “screen in rotation” setting is removed.
- After updating from 0.4.2, reinstall the dashboard in your resolution and assign it to the screen again.

Only 854×480 has been tried on a wheel (see the release notes).

#### 0.4.2 <a id="v042-en"></a>

- **Settings** brings together Installation, Updates, Languages and Developer tools. The language follows SimHub.
- AmbitiousUpdater displays progress and runs the update after confirmation. The plugin authenticates the signed GitHub manifest.
- The update archives verified older official dashboards. Check your wheel's dashboard assignment afterwards. Rollback can restore backed-up plugin and dashboard files.
- The SimHub sidebar displays the Ambitious icon.

#### 0.4.1 <a id="v041-en"></a>

- **Settings → Language** shows the active language. The plugin follows SimHub's language and refreshes its interface without restarting. French (France) displays the French interface; all other languages display the English interface.

#### 0.4.0 <a id="v040-en"></a>

- Guided Home to install the dashboard, check dependencies and personalise the profile.
- Studio with dashboard preview, element selection and per-screen settings, depending on available capabilities.
- Themes, palettes, background and logo can be customised. The installer provides NeoRed LMU Data Plugin, by Haagel.

### 0.3 series (history) <a id="non-publie-en"></a>

This section describes the 0.3 state before 0.4: the "to be proven in acceptance testing" mention comes from that time.

#### 0.3.0, candidate version <a id="v030-en"></a>

Fixed in 0.3.0.14: your settings (identity, logo, backgrounds, colors, labels, screens) reach the dashboard again; to be proven in acceptance testing. Since 0.3.0.15, the name, its display and the number are typed in the Studio (Idle screen). Since 0.3.0.16, themes also colour the decoration that stayed fixed.

Fixed in 0.3.0.17, to be proven in acceptance testing:

- the switches look like those of the mockups;
- on Home, "See the instructions" opens Installation with the steps shown;
- a single "Ambitious Dashboard" title in SimHub, without the four chips; an update is announced on Home, and a dot marks its tab;
- the logo of the idle screen is chosen, placed and restored by clicking it in the Studio;
- the SimHub version is read correctly (it made every update be refused);
- NeoRed LMU Data Plugin 1.6.1.3, by Haagel ([official page](https://community.lemansultimate.com/index.php?threads/simhub-plugin-dashboards-overlays-led-profiles-streamdeck-strategy-planner-and-more-last-update-26-06-2026-v1-6-1-3.7638/)), is offered for copy in trial versions; it is not redistributed publicly without its author's written agreement.

What the 0.3 series brings, in driver language:

- **One page in SimHub, eight tabs**: Home, Studio, Buttons, Vehicle, Installation, Updates, Diagnostics and Settings. The Settings page is not implemented in this version.
- **Your 0.2 series profile is carried over**, with a backup copy made before anything is written.
- **French and English** for the interface. The language follows Windows (English if Windows is neither French nor English), with no selection screen; to be proven in acceptance testing.
- **Dashboard installation from the plugin**, with the state of the dependencies and a backup of previous versions.
- **Car and class detection**, profiles per class and rules matching a car, with a rule tester.
- **Buttons: one screen = one button**, plus global actions and long press. The assignments to the wheel buttons are unproven assumptions.
- **Studio**: drawn preview of the dashboard, role palette to dress the whole dashboard in the team colors, setting of one element, themes, import and export.
- **Fixed 850×480 dashboard** connected to the plugin: Race and Relative screens, among others. The links remain to be proven in acceptance testing.
- **Updates through GitHub**: automatic check every 24 hours or on demand, nothing installs without your consent, rollback of the plugin only.
- **Third-party NeoRed LMU Data Plugin**, by Haagel: detected; copy offered in trial versions, otherwise installed from its official page.
- **Documentation in French and English**: manuals, README, glossary.

#### Known limits of this candidate version <a id="v030-limites-en"></a>

These limits are those of the 0.3 series, which was not published as a stable version. The current limits are in the README of the public repository.
