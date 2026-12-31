[English](README.en.md) · **Français**

# Ambitious Dashboard <a id="ambitious-dashboard"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/user-manual/img/logo-horizontal-dark.png">
  <img src="docs/user-manual/img/logo-horizontal.png" alt="Logo d'Ambitious Dashboard">
</picture>

*Your dashboard. Your identity. Your race.*

Dashboard simracing gratuit pour SimHub : un plugin et un dashboard pour les volants à écran, conçus pour Le Mans Ultimate. Tu choisis la disposition, les couleurs, les images et les alertes, avec un profil par type de voiture.

## Télécharger <a id="telecharger"></a>

**[Installeur Windows 0.5.4](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/download/v0.5.4/AmbitiousDashboard-0.5.4-setup.exe)** · [Sommes SHA-256](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/download/v0.5.4/SHA256SUMS.txt) · [Notes de version](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/tag/v0.5.4)

Le dashboard est inclus dans le plugin : son assistant installe celui qui correspond à ton écran (854×480, 800×480, 1024×600, 1280×400, 480×480 ou 800×800).

> Windows peut afficher un avertissement, car l’installeur n’est pas signé.

## Ce qu'il faut <a id="prerequis"></a>

- SimHub (version visée : 9.13.5), Le Mans Ultimate et un volant à écran.
- NeoRed LMU Data Plugin, œuvre de Haagel. L’installeur inclut la version 1.6.1.3. [Page officielle](https://community.lemansultimate.com/index.php?threads/simhub-plugin-dashboards-overlays-led-profiles-streamdeck-strategy-planner-and-more-last-update-26-06-2026-v1-6-1-3.7638/).

## Installer <a id="installer"></a>

1. Lance l’installeur et indique le dossier de SimHub. Si SimHub est ouvert, l’installeur te demande l’autorisation de le fermer.
2. Ouvre SimHub et active Ambitious Dashboard et NeoRed dans « Add/remove features ».
3. Suis l'Assistant d'Ambitious Dashboard (dépendances, format d'écran, dashboard), puis affecte le dashboard à ton volant dans SimHub.

## Nouveautés de la 0.5.4 <a id="nouveautes-054"></a>

- **Carburant** : calcul plus fiable (litres et énergie virtuelle), page plus lisible, avertissement si un tour de plus ne passerait pas.
- **Bloc central** : cinq styles au choix, fonctions intégrées, trois apparences de batterie. L'Ancien modèle de la 0.5.3 reste disponible.
- **Thèmes et alertes** : contours, fonds de tuile et menu suivent le thème ; Lap review lisible avec tous les thèmes ; durée d'affichage des alertes réglable ; la police Roboto Condensed s'installe toute seule.
- **Volants et barres** : volants renommables, barre du haut plus grande, widgets à déplacer ou retirer, menus Commandes et Affichage.
- **Assistant et mises à jour** : nom et numéro du pilote, import d'un profil avec une simple confirmation, bêtas proposées sur le canal Bêta.

## Nouveautés de la 0.5.3 <a id="nouveautes-053"></a>

- **Barres composables** : choisis les widgets du haut et du bas, clique sur une tuile pour changer son contenu, ses couleurs et sa taille. Nouvelle disposition Classic par défaut ; plus d'onglet Identity (clique sur le nom, le numéro ou le logo).
- **Assistant de démarrage** : importe un profil ou crée ton look, le dashboard s'installe tout seul.
- **Nouvel installeur et nouveau désinstalleur** : garder ou supprimer tes données.

## Nouveautés de la 0.5.2 <a id="nouveautes-052"></a>

- **Ambitious Menu** : il affiche les vraies valeurs de LMU. Sur Pitstop, tu règles depuis le volant énergie virtuelle, fuel ratio, pneus, aéro, pressions, conduits, freins et réparations ; Electronics reste en lecture seule.
- **Plugin mémoire partagée de LMU** : l'assistant l'installe et l'active après ta confirmation. La page Installation a une carte par élément.
- **Dashboard** : disposition Centre compact, tuiles réglables une à une, widget Pneus en cinq styles, alertes en style Contour, six drapeaux refaits, fond d'écran par écran, palette sur tous les écrans, Mes thèmes, profil de classe dans l'en-tête avec Synchro avec Default.
- **Mise à jour** : AmbitiousUpdater force la fermeture de SimHub quand elle ne se fait pas seule.

## Nouveautés de la 0.5.1 <a id="nouveautes-051"></a>

- **Boutons** : la page est refaite. Une liste d'actions (écrans, navigation entre écrans) où chaque ligne reçoit un bouton de ton volant. Un bouton associé à Relatif affiche bien l'écran Relatif. Le type d'appui (court, long) se choisit dans SimHub.
- **À propos et signalement** : Réglages → À propos affiche les versions et les liens. « Signaler un bug ou une suggestion » ouvre la page « nouvelle anomalie » du dépôt, préremplie ; rien n'est envoyé à ta place. Un lien permet aussi de soutenir le projet (montant libre).
- **Reset** : Réglages → Reset remet Ambitious Dashboard à l'état d'usine, avec une sauvegarde automatique avant l'effacement et une proposition de mise à jour si une nouvelle version existe.

## Nouveautés de la 0.5.0 <a id="nouveautes"></a>

- **Assistant** au premier démarrage, avec le choix de la résolution de l'écran du volant.
- **Studio** revu : disposition par zones, couleurs et thèmes, fond et logo, identité du pilote.
- **Alertes** : emplacement, activation une par une, taille des textes.
- **Profils par volant** : Défaut, Hypercar, LMP2, LMP3, LMGT3 et Nascar ; créer, renommer, dupliquer, supprimer, copier d'un volant à l'autre.
- **Sauvegarde** : « Exporter la sélection » écrit un fichier qui permet de refaire le même dashboard ; « Importer un fichier » le relit.
- **Voitures** : des règles associent une voiture ou une catégorie à un profil.

## Aperçu <a id="apercu"></a>

![Capture d’écran de l’assistant, étape 1 : vérification des dépendances](docs/user-manual/img/assistant-ok-fr.png)

*Assistant : la vérification des dépendances au premier démarrage*

![Studio, onglet Dashboard : disposition et zone choisie](docs/user-manual/img/studio-dashboard-fr.png)

*Studio : la disposition, et les réglages de la zone cliquée dans l’aperçu*

![Studio, onglet Thèmes : thème général et palette de l’écran](docs/user-manual/img/studio-themes-fr.png)

*Studio : thèmes et couleurs*

![Studio, onglet Alertes : emplacements et interrupteurs](docs/user-manual/img/studio-alerts-fr.png)

*Studio : où s’affichent les alertes, et lesquelles*

![Studio, onglet Profils : mes volants et leurs profils](docs/user-manual/img/studio-profiles-fr.png)

*Studio : mes volants et leurs profils, export et import*

![Capture d’écran de la page Boutons : la liste des actions et le bouton du volant de chacune](docs/user-manual/img/buttons-ok-fr.png)

*Boutons : une action par ligne, le bouton du volant à droite*

![Onglet Voitures : les règles](docs/user-manual/img/vehicle-ok-fr.png)

*Voitures : quelle voiture utilise quel profil*

![Réglages, page Installation : dashboard conforme](docs/user-manual/img/settings-ok-fr.png)

*Réglages : le dashboard installé et ses dépendances*

![Aperçu dessiné de l’écran Course dans le Studio](docs/user-manual/img/dashboard-course-all.png)

*Écran Course (aperçu dessiné par le Studio, valeurs d’exemple). Les libellés du dashboard sont en anglais.*

![Aperçu dessiné de l’écran Relatif dans le Studio](docs/user-manual/img/dashboard-relative-all.png)

*Écran Relatif (aperçu dessiné par le Studio)*

## Mises à jour <a id="mises-a-jour"></a>

Le plugin cherche les nouvelles versions dans **Réglages → Mises à jour**. Rien ne se télécharge ni ne s'installe sans ta confirmation. L'assistant AmbitiousUpdater affiche la progression et remplace les fichiers. Le plugin n'accepte que le manifeste de mise à jour signé publié avec la version. Tu peux aussi télécharger l'installeur à la main depuis la [page des versions](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases).

Après une mise à jour depuis la 0.4.2, repasse par **Réglages → Installation** : installe le dashboard à la résolution de ton écran, puis réaffecte-le à l'écran dans SimHub.

## Limites connues <a id="limites"></a>

- Seul le format 854×480 a été essayé sur un volant ; les cinq autres ne le sont pas.
- La reconnaissance des catégories LMP2, LMP3, LMGT3 et NASCAR reste à vérifier en jeu.
- La page Carburant, le calcul de fin de course et l'animation de la batterie restent à vérifier en course réelle.

## Manuels <a id="manuels"></a>

[Manuel utilisateur](docs/user-manual/README.md) (français et anglais).

## Retours <a id="retours"></a>

Un problème ou une idée : utilise Réglages → À propos → « Signaler un bug ou une suggestion », ou ouvre un [ticket](https://github.com/Ambitious-dashboard/ambitious-dashboard/issues). Ne joins ni donnée personnelle ni mot de passe.

## Crédits et licence <a id="credits"></a>

NeoRed LMU Data Plugin est l’œuvre de Haagel.

Aucune licence n'est encore choisie : tous droits réservés.
