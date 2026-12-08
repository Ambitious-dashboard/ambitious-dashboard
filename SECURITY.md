# Sécurité / Security <a id="securite"></a>

## Français <a id="fr"></a>

Ce document dit ce que fait et ne fait pas Ambitious Dashboard en matière de sécurité, sans promesse non prouvée. Ce qui suit décrit la version 0.4.2.

### Signaler un problème <a id="signaler"></a>

Le canal est un ticket public sur la [page des tickets](https://github.com/Ambitious-dashboard/ambitious-dashboard/issues) du dépôt. Décris l'effet constaté, sans détail sensible : pas de jeton, pas de mot de passe, pas de chemin personnel, pas de capture qui montre des données privées, et pas de mode d'emploi pour exploiter la faille. L'activation des tickets est une décision du mainteneur : à confirmer.

Un signalement privé par GitHub ne sera cité ici que s'il est activé par le mainteneur : à confirmer. Aucune adresse e-mail n'est publiée.

### Versions concernées <a id="versions"></a>

La version stable actuelle est la 0.4.2, publiée sur la [page des versions](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases) du dépôt public. Une bêta peut être publiée comme préversion avant une stable : elle porte le même numéro.

### Ce que le plugin envoie sur le réseau <a id="reseau"></a>

- Aucune télémétrie : le plugin n'envoie ni données de pilotage, ni profil, ni identifiant de machine.
- La seule communication prévue est la vérification de version auprès de GitHub. L'identifiant envoyé avec la requête (User-Agent) ne contient que le numéro de version du plugin.
- Rien ne se télécharge ni ne s'installe sans ton accord.
- Les mises à jour GitHub exigent un manifeste signé : le plugin vérifie la signature avec une clé publique intégrée, puis contrôle chaque fichier téléchargé avec la somme SHA-256 et la taille de ce manifeste.

### Intégrité des téléchargements <a id="integrite"></a>

Chaque fichier à télécharger doit être accompagné d'une somme SHA-256. Cette somme permet de vérifier que le fichier reçu est identique à celui qui a été publié : elle protège contre une corruption ou une modification en route, c'est une **intégrité**. Elle ne prouve pas qui a publié le fichier : ce n'est pas une **authenticité**.

Le manifeste de mise à jour est signé. Les fichiers du plugin et l'installeur ne sont pas signés : Windows peut afficher un avertissement. Vérifie la somme SHA-256 de l'installeur et télécharge uniquement depuis la [page des versions](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases) du dépôt.

## English <a id="en"></a>

This document states what Ambitious Dashboard does and does not do about security, without unproven promises. What follows describes version 0.4.2.

### Report a problem <a id="signaler-en"></a>

The channel is a public issue on the repository's [issues page](https://github.com/Ambitious-dashboard/ambitious-dashboard/issues). Describe the effect you observed, without sensitive details: no token, no password, no personal path, no screenshot showing private data, and no step-by-step way to exploit the flaw. Enabling issues is the maintainer's decision: to be confirmed.

A private report through GitHub will be mentioned here only if the maintainer enables it: to be confirmed. No e-mail address is published.

### Affected versions <a id="versions-en"></a>

The current stable version is 0.4.2, published on the [releases page](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases) of the public repository. A beta can be published as a pre-release before a stable version: it has the same number.

### What the plugin sends over the network <a id="reseau-en"></a>

- No telemetry: the plugin sends no driving data, no profile and no machine identifier.
- The only planned communication is the version check with GitHub. The identifier sent with the request (User-Agent) contains only the plugin version number.
- Nothing is downloaded or installed without your consent.
- GitHub updates require a signed manifest: the plugin verifies the signature with a built-in public key, then checks every downloaded file against the SHA-256 sum and size in that manifest.

### Download integrity <a id="integrite-en"></a>

Each downloadable file must come with a SHA-256 sum. This sum lets you check that the file you received is identical to the one that was published: it protects against corruption or modification in transit, it is **integrity**. It does not prove who published the file: it is not **authenticity**.

The update manifest is signed. The plugin files and the installer are not signed: Windows may show a warning. Check the SHA-256 sum of the installer and download only from the repository's [releases page](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases).
