# Installation <a id="installation"></a>

Ce chapitre explique comment mettre Ambitious Dashboard en place.
La procédure normale est l'installeur Windows, publié sur la [page des versions](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases) du dépôt public. La copie manuelle des fichiers reste possible.

## Avant de commencer <a id="installation-avant"></a>

1. Vérifie que SimHub est installé. Le produit est testé avec SimHub 9.13.5.
2. Ferme SimHub.
3. Si tu as déjà un dossier de données du plugin, sauvegarde-le. Il se trouve ici : `%LocalAppData%\AmbitiousDashboard\`.
4. Repère le dossier de SimHub. C'est celui qui contient le fichier `SimHubWPF.exe`.

## Ce qui existe à ce jour <a id="installation-etat"></a>

Chaque version stable est publiée sur la page des versions du dépôt public. Voici ce que tu y trouves.

| Élément | État |
|---|---|
| Installeur du plugin (`AmbitiousDashboard-<version>-setup.exe`) | Publié. Il n'est pas signé : Windows peut afficher un avertissement. Il inclut NeoRed LMU Data Plugin |
| Dashboard (`Ambitious.Dashboard.<version>.simhubdash`) | Publié. Il est aussi embarqué dans le plugin, qui l'installe, le désinstalle et le répare |
| Sommes de contrôle (`SHA256SUMS.txt`) | Publiées : une somme SHA-256 pour l'installeur et le dashboard |
| Fichiers de la mise à jour intégrée | Publiés avec le manifeste signé (`latest.json`) : le plugin les télécharge lui-même, après ta confirmation |
| Archive de secours (.zip) | Non publiée. La copie manuelle se fait avec les trois fichiers du plugin de la page des versions |
| Versions bêta | Une bêta peut être publiée comme préversion sur la page des versions, en téléchargement manuel. Elle précède la stable et porte le même numéro |

L'installation, la mise à jour et la désinstallation par l'installeur ont été essayées par le mainteneur pour la 0.4.2. Les choix à l'écran de l'installeur (dossier de SimHub, garder ou supprimer tes réglages à la désinstallation) restent décrits par le script d'installation.

## Installer le plugin à la main <a id="installation-manuelle"></a>

Prends les trois fichiers du plugin sur la page de la version stable (les mêmes que ceux de la mise à jour intégrée). Les étapes ci-dessous les copient dans le dossier de SimHub.

### Les trois fichiers <a id="installation-fichiers"></a>

| Fichier | Rôle |
|---|---|
| `User.Ambitious.dll` | Le plugin lui-même |
| `Ambitious.Core.dll` | Le cœur du plugin |
| `AmbitiousUpdater.exe` | L'assistant qui remplace les fichiers pendant une mise à jour |

Les trois fichiers vont ensemble.
Ne copie pas un fichier seul.

Le dashboard (fichier `.simhubdash`) est aussi joint à la version. Il ne sert qu'en secours (étape 6) : le plugin le contient déjà.

### Pas à pas <a id="installation-pas"></a>

1. Ferme SimHub. Vérifie qu'il n'est plus dans la zone de notification de Windows.
2. Télécharge les trois fichiers du plugin dans un dossier de ton choix.
3. Fais un clic droit sur chacun des trois fichiers, puis « Propriétés ». Si une case « Débloquer » est affichée en bas, coche-la et valide. Voir [Avertissements de Windows](#installation-windows).
4. Copie les trois fichiers à la racine du dossier de SimHub, à côté de `SimHubWPF.exe`. Ce dossier demande souvent les droits d'administrateur : accepte la fenêtre de Windows. Remplace les fichiers existants.
5. Lance SimHub et active le plugin : voir [Activer le plugin dans SimHub](#installation-activer).
6. Dans le plugin, Réglages, section Installation, installe le dashboard : voir [Installer le dashboard](#installation-dashboard). Seulement si cet onglet ne fonctionne pas, importe à la main le fichier `.simhubdash` de la version dans SimHub.

### Avertissements de Windows <a id="installation-windows"></a>

Les fichiers et l'installeur ne sont pas signés. Deux réactions de Windows sont possibles.

- Windows peut afficher un avertissement de type SmartScreen quand tu ouvres un fichier non signé. Ce serait attendu, pas le signe d'un problème.
- Windows peut marquer les fichiers décompressés comme venant d'Internet. La case « Débloquer » des Propriétés (étape 3) sert alors à lever ce marquage. Sans ce geste, SimHub pourrait refuser de charger le plugin.

Si tu vois un autre avertissement, ou si le plugin n'est pas chargé, ouvre [Dépannage](07-depannage.md#depannage).

### Vérifier les fichiers (facultatif) <a id="installation-hash"></a>

La version est accompagnée d'un fichier `SHA256SUMS.txt` qui donne la somme de contrôle SHA-256 de l'installeur et du dashboard.
Compare la somme d'un fichier téléchargé avec cette liste, par exemple avec `certutil -hashfile <fichier> SHA256` dans un terminal Windows.
Cette somme prouve qu'un fichier n'est pas abîmé ou tronqué. Elle ne prouve pas qui l'a fabriqué.

## Activer le plugin dans SimHub <a id="installation-activer"></a>

1. Dans SimHub, ouvre « Add/remove features ».
2. Active l'entrée « Ambitious Dashboard ».
3. Relance SimHub si SimHub te le demande.
4. Dans le menu de gauche de SimHub, ouvre l'entrée « Ambitious Dashboard ».
5. Tu dois voir l'en-tête du plugin et ses onglets : Studio, Commandes, Voitures, Réglages, plus « Assistant » tant qu'une étape du premier démarrage manque. L'Installation, les Mises à jour et les Langues sont des sections de Réglages.
6. Le numéro de version s'affiche en haut à droite, sous la forme « v… ».

Si l'interface ne s'affiche pas, ouvre [Dépannage](07-depannage.md#depannage).

## Installer le plugin dont dépend le dashboard <a id="installation-dependances"></a>

### Pourquoi il est nécessaire <a id="installation-dep-pourquoi"></a>

Le dashboard utilise des données de Le Mans Ultimate fournies par le plugin LMU_NeoRedPlugin (NeoRed LMU Data Plugin).
Ce plugin est l'œuvre de **Haagel** : [page officielle](https://community.lemansultimate.com/index.php?threads/simhub-plugin-dashboards-overlays-led-profiles-streamdeck-strategy-planner-and-more-last-update-26-06-2026-v1-6-1-3.7638/).
Dans Ambitious Dashboard, il est marqué « requis ».
Ambitious Dashboard ne télécharge rien.
L'installeur inclut sa version 1.6.1.3, et le plugin propose de la copier après ton accord.
Sans l'installeur, tu la télécharges sur la page officielle.
Les anciens plugins Redadeg et georace, quand ils sont dans le dossier de SimHub, sont signalés ; rien n'est supprimé.

La section Installation de Réglages ([Installation](04-pages.md#page-install)) montre l'état de ce plugin :

| Étiquette | Ce que ça veut dire |
|---|---|
| Absent | Le fichier `NeoRed.lmuDataPlugin.dll` n'est pas à la racine du dossier de SimHub |
| Présent | Le fichier est trouvé et sa version est assez récente |
| Version insuffisante | Le fichier est trouvé, mais sa version est trop ancienne. La carte indique la version minimale |
| Inconnu | Le fichier ou le dossier de SimHub n'a pas pu être lu |

« Présent » ne prouve pas que tu l'as activé dans SimHub.
Le plugin Ambitious ne le vérifie pas.

### Pas à pas <a id="installation-dep-pas"></a>

Quand la carte propose la version fournie :

1. Ouvre Réglages, section Installation. Repère la carte « NEORED LMU DATA PLUGIN ».
2. Clique sur « Installer la version fournie », ou sur « Mettre à jour avec la version fournie » si une version plus ancienne est là.
3. Lis la question : SimHub va être fermé, enregistre ton travail avant. Clique sur « Confirmer ».
4. Une petite fenêtre d'Ambitious Dashboard ferme SimHub, copie le fichier, puis relance SimHub toute seule ; elle te rappelle de vérifier que NeoRed est activé et reste ouverte jusqu'à « Fermer ». Ton ancien fichier, s'il y en avait un, est gardé dans `%LocalAppData%\AmbitiousDashboard\updates\replaced\`.
5. Quand SimHub est de retour, vérifie que le plugin est actif dans « Add/remove features » et active-le s'il ne l'est pas.
6. Reviens dans la section Installation : la carte doit dire « Présent » avec la version 1.6.1.3.

L'installeur pose la même question avant de copier le fichier, SimHub fermé.

Quand la carte ne propose rien, à la main :

1. Clique sur « Comment l'installer ». Une aide en 4 étapes s'affiche.
2. Ferme SimHub.
3. Télécharge le plugin sur sa page officielle (lien « Page officielle » de la carte), version minimale indiquée.
4. Copie le fichier `NeoRed.lmuDataPlugin.dll` à la racine du dossier de SimHub, à côté de `SimHubWPF.exe` (le bouton « Ouvrir le dossier SimHub » y mène).
5. Relance SimHub, puis active le plugin dans « Add/remove features ».
6. Reviens dans la section Installation et clique sur « Vérifier » : l'étiquette doit passer à « Présent ».

## Installer le dashboard <a id="installation-dashboard"></a>

Le dashboard s'installe depuis le plugin, avec le bouton « Installer ».
C'est toujours le plugin qui l'installe, jamais l'installeur ni une copie manuelle.
Il suffit de deux clics : « Installer », puis « Confirmer ».
Le plugin copie le dashboard dans le dossier `DashTemplates` de SimHub.
Il ne supprime ni n'écrase rien.
Il installe le dashboard à la résolution de l'écran déclaré dans l'assistant ; pour une autre taille, la forme la plus proche. Le dossier porte la version et la résolution, par exemple « Ambitious Dashboard 0.5.0 854x480 ».

1. Ouvre Réglages, section [Installation](04-pages.md#page-install), ou l'[assistant](04-pages.md#page-assistant).
2. Clique sur « Installer ».
3. Lis le message de confirmation, puis clique sur « Confirmer ».
4. Attends la fin de la copie. Ne ferme pas SimHub.
5. Le message « Dashboard installé » apparaît.
6. Si le dashboard n'apparaît pas dans la liste de SimHub, redémarre SimHub toi-même. Le plugin ne ferme jamais SimHub.
7. Affecte le dashboard à ton appareil : voir [Première configuration](03-premiere-configuration.md#config-affecter).

Si l'installation est impossible, le plugin le dit :

| Message | Quoi faire |
|---|---|
| « Impossible d'écrire dans le dossier de SimHub » | Relance SimHub en administrateur, puis recommence |
| « Dossier introuvable » | Utilise « Ouvrir dans SimHub » : le plugin prépare le fichier du dashboard à importer |
| « Un fichier du dashboard est utilisé » | Ferme le dashboard dans Dash Studio et dans SimHub, puis recommence |

Le détail de chaque cas est dans [Dépannage](07-depannage.md#depannage).

## Si tu utilisais la version 0.2 <a id="installation-ancienne"></a>

Au premier démarrage, le plugin peut convertir ton profil de la version 0.2.
Il fait d'abord une copie de sauvegarde dans le dossier de données.
Cette conversion est « à prouver en recette ».

- Ne rouvre pas l'ancienne version ensuite. Elle ne comprendrait pas le nouveau profil.
- Pour revenir en arrière, remets la copie de sauvegarde.
- Les anciens dossiers `Ambitious Dashboard` restent dans `DashTemplates`. La section Installation les signale « Obsolète ».
- La nouvelle version s'installe à côté. Tes anciennes versions et leurs retouches restent en place.
- Le bouton « Archiver les anciennes versions » les copie dans les sauvegardes, puis les retire de `DashTemplates`.

## Désinstaller <a id="installation-desinstaller"></a>

Ordre conseillé : retire d'abord le dashboard depuis Réglages, section Installation, tant que le plugin est encore là, puis retire le plugin.

| Élément | Comment |
|---|---|
| Le dashboard | Réglages, section Installation, bouton « Désinstaller », puis « Confirmer ». Chaque dossier « Ambitious Dashboard » est copié dans les sauvegardes, puis retiré. Ton profil et ton journal ne sont pas touchés. À prouver en recette |
| Le plugin, à la main | Ferme SimHub, puis supprime les trois fichiers du dossier de SimHub. Tes réglages, profils et sauvegardes restent dans `%LocalAppData%\AmbitiousDashboard\` : supprime ce dossier seulement si tu veux les perdre. Un dashboard encore présent dans SimHub y reste jusqu'à ce que tu le retires toi-même. À prouver en recette |
| Le plugin, par l'installeur | Le désinstalleur retire les trois fichiers, laisse tes dashboards tels quels, et garde tes données sauf si tu demandes de les supprimer. Essayé par le mainteneur pour la 0.4.2 |

## Vérifier que tout est en place <a id="installation-verifier"></a>

Ouvre Réglages, section Installation.
Contrôle ces points.

| Point | Résultat attendu |
|---|---|
| Carte « SimHub » | « Compatible », avec la version détectée et le dossier `DashTemplates` trouvé |
| Ligne « Écriture dans DashTemplates » | « autorisée » |
| Carte « NEORED LMU DATA PLUGIN » | « Présent » |
| Carte « Ambitious Dashboard » | « Conforme », « Fichiers vérifiés » complet |

Si un point est différent, ouvre [Dépannage](07-depannage.md#depannage).
