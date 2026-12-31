# Questions fréquentes <a id="faq"></a>

Les réponses décrivent le plugin d'après son code et ses textes. Ce qui n'a pas encore été vu dans SimHub est signalé « à prouver en recette » ; la liste est dans [Fonctions et statuts](91-fonctions-statuts.md#fonctions-statuts). Les mots techniques sont dans le [glossaire](90-glossaire.md#glossaire).

## Compatibilité et prérequis <a id="faq-compatibilite"></a>

### Avec quelles versions de SimHub et du jeu ? <a id="faq-versions"></a>

Le plugin est testé avec **SimHub 9.13.5** (relevé du 2026-11-23). Il vise Le Mans Ultimate ; aucun numéro de version du jeu n'est annoncé. Avec une autre version de SimHub, le comportement n'est pas garanti : la section Installation de Réglages affiche la version de SimHub détectée.

### Faut-il un autre plugin ? <a id="faq-neored"></a>

Oui : le dashboard lit les données de Le Mans Ultimate grâce au plugin **NeoRed** (« requis », d'après la section Installation de Réglages). C'est l'œuvre de Haagel. Le plugin Ambitious Dashboard le détecte, ne le télécharge jamais, et te guide (« Page officielle », « Comment l'installer », « Ouvrir le dossier SimHub ») ; les versions d'essai proposent en plus de copier la version fournie, après ton accord. Voir [Dépendances](02-installation.md#installation-dependances) et [Dépendances : NeoRed](06-mises-a-jour.md#mises-a-jour-dependances).

### Sur quel écran le dashboard s'affiche-t-il ? <a id="faq-ecran"></a>

Sur l'écran de ton volant ou un écran dédié, aux résolutions 800×480, 854×480, 1024×600, 1280×400, 480×480 et 800×800 ; pour une autre taille, la forme la plus proche. Il doit être affecté à ton appareil dans SimHub : la section Installation de Réglages donne les étapes, indicatives. Sur un volant, seul le 854×480 a été essayé.

## Mes données <a id="faq-donnees"></a>

### Ma configuration de la version 0.2 est-elle conservée ? <a id="faq-migration"></a>

Au démarrage de SimHub, le plugin est conçu pour reprendre ton profil de la série 0.2 et le convertir. Avant, il en fait une copie de sauvegarde à côté (un fichier `profile.backup-0.2.x-<date>.json` dans le dossier de données). Un rapport de migration est lisible ensuite.

**Attention :** une fois converti, le profil n'est plus lisible par l'ancienne version. Si tu rouvres l'ancienne version, elle risque de l'abîmer : remets alors la copie de sauvegarde. Avant toute installation, copie toi-même `%LocalAppData%\AmbitiousDashboard\`, SimHub fermé.

Cette migration est à prouver en recette.

### Où sont mes réglages ? <a id="faq-dossier"></a>

Dans `%LocalAppData%\AmbitiousDashboard\` : ton profil et tes réglages, les règles de voitures, les images choisies, le journal (`logs\`), les sauvegardes (`backups\`) et les fichiers de mise à jour (`updates\`). Pour sauvegarder tes réglages, copie ce dossier SimHub fermé. Le plugin n'écrit pas ses réglages dans le dossier de SimHub ; il y écrit seulement le dashboard (dans DashTemplates) quand tu l'installes, et les fichiers du plugin lors d'une mise à jour que tu as confirmée.

### Le plugin envoie-t-il des données ? <a id="faq-donnees-envoyees"></a>

La seule connexion prévue est la vérification des mises à jour auprès de GitHub : elle n'envoie que le numéro de version du plugin. Aucune statistique d'usage n'est envoyée. Un téléchargement ne part que si tu l'acceptes. Comme aucun appel réseau n'a été exécuté en vrai, cela reste à prouver en recette.

### Dans quelle langue s'affiche le plugin ? <a id="faq-langue"></a>

Le plugin existe en **français** et en **anglais**. Il suit la langue configurée dans SimHub : le français de France affiche l'interface en français, toutes les autres langues l'affichent en anglais. La section Langues de Réglages indique la langue détectée ; elle est en lecture seule (voir [Réglages](04-pages.md#page-settings)). Les textes du dashboard lui-même (POS, LAPS, TYRES…) sont en anglais quel que soit le choix.

## Utilisation <a id="faq-usage"></a>

### Puis-je avoir plusieurs volants ? <a id="faq-volants"></a>

Oui : déclare-les dans l'assistant ou dans le menu « Volant » du Studio. Chaque volant a ses profils, et « Copier vers » les recopie vers un volant de même résolution. Deux volants de résolutions différentes n'ont pas encore été essayés.

### Comment garder mes réglages si je réinstalle mon PC ? <a id="faq-sauvegarde"></a>

Dans Studio, onglet « Profils », coche les profils puis « Exporter la sélection ». Après réinstallation, « Importer un fichier ». Le fichier emporte les réglages, les règles des voitures, le volant, les boutons, la langue et les images. Ce parcours complet n'a pas encore été essayé après une désinstallation.

### Le plugin ferme-t-il SimHub ? <a id="faq-fermeture"></a>

Pas pour installer ou réparer le dashboard : le plugin ne ferme ni ne relance SimHub à ce moment-là. Pour une **mise à jour du plugin**, SimHub doit se fermer puis se relance tout seul, mais seulement après ta confirmation (voir [Installer une mise à jour du plugin](06-mises-a-jour.md#mises-a-jour-installer)). Cette fermeture et cette relance sont à prouver en recette.

### Une mise à jour efface-t-elle mes réglages ? <a id="faq-maj-reglages"></a>

La page Mises à jour dit que tes profils et tes réglages du plugin ne sont pas touchés. Pour le dashboard, une copie de secours de ta version retouchée est faite avant de la remplacer. Fais quand même ta propre copie la première fois. À prouver en recette.

### Que fait « Désinstaller » dans la section Installation de Réglages ? <a id="faq-desinstaller"></a>

Il copie chaque dossier « Ambitious Dashboard » dans les sauvegardes (copie vérifiée), puis le retire de DashTemplates. Ton profil et ton journal ne sont pas touchés. Il ne désinstalle pas le plugin lui-même : pour le retirer, supprime à la main les trois fichiers du dossier de SimHub (voir [Désinstaller](02-installation.md#installation-desinstaller)) ; la désinstallation par l'installeur a été essayée par le mainteneur pour la 0.4.2. À prouver en recette.

### Puis-je utiliser le clavier au lieu des boutons du volant ? <a id="faq-clavier"></a>

Oui en principe, mais dans SimHub les contrôles clavier sont désactivés par défaut : active-les dans « Controls and events ». La page Commandes le rappelle tant qu'aucun appui n'a été reçu. À prouver en recette.

### Pourquoi mon écran affiche-t-il « — » ? <a id="faq-tiret"></a>

Le tiret veut dire « valeur indisponible », pas zéro : pas de jeu lancé, voiture sans cette donnée, ou source non fournie. Voir [Des valeurs affichent « — »](07-depannage.md#depannage-valeurs).

### D'où viennent les captures de ce manuel ? <a id="faq-captures"></a>

De SimHub avec la version 0.5.0, sans jeu lancé, sauf celle de l'assistant, prise hors SimHub avec des données d'exemple. Les images du dashboard sont des aperçus dessinés par le Studio : aucune ne montre un volant réel.

## Mises à jour et publication <a id="faq-publication"></a>

### Existe-t-il une version bêta ? <a id="faq-beta"></a>

Une bêta peut être publiée comme préversion sur la page des versions du dépôt public, à télécharger à la main. Elle porte le même numéro que la stable qui la suit. Le choix de canal « Bêta » de la section Mises à jour se replie sur le canal stable et le dit tant que le manifeste de mise à jour ne propose pas de bêta.

### Y a-t-il un installeur ? <a id="faq-installeur"></a>

Oui. L'installeur Windows est publié sur la page des versions du dépôt public. Il n'est pas signé : Windows peut afficher un avertissement. Il inclut NeoRed LMU Data Plugin. Suis le chapitre [Installation](02-installation.md#installation). Le dashboard, lui, est installé par le plugin, jamais par l'installeur.

### Les mises à jour sont-elles signées ? <a id="faq-signature"></a>

Le **manifeste** de mise à jour est signé : le plugin refuse un manifeste dont il ne peut pas vérifier la signature, puis contrôle chaque fichier téléchargé avec la somme SHA-256 et la taille du manifeste. En revanche, l'installeur et les fichiers du plugin ne sont pas signés : Windows peut afficher un avertissement. Voir [Avertissements de Windows](02-installation.md#installation-windows).

## Le projet <a id="faq-projet"></a>

### Puis-je proposer du code ou des modifications ? <a id="faq-contribuer"></a>

Le code du plugin n'est pas public : il n'y a pas de demande de modification (pull request) possible. Tu peux en revanche ouvrir un ticket pour signaler un problème ou donner un retour.

### Où signaler un problème ? <a id="faq-signaler"></a>

Sur la page des tickets du dépôt public : [github.com/Ambitious-dashboard/ambitious-dashboard/issues](https://github.com/Ambitious-dashboard/ambitious-dashboard/issues). Donne la version du plugin, ce que tu faisais et le texte du message, sans information sensible. Détails : [Signaler un problème](07-depannage.md#depannage-signaler). Les versions publiées sont sur la page [des versions](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases).
