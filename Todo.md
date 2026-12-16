# A faire
1. ⬜ Frank : première publication sur Open VSX à la main (open-vsx.org, dépôt du `.vsix`), puis politique Trusted Publishing Open VSX (`FrankSAURET/abriand-sin`, `publier.yml`, `marketplace`).

## Pour plus tard
1. ⏳ Créer des profils html/arduino/python/microbit
1. ⏳ Rendre les chemins linux compatibles
1. ⏳ Capture réseau réelle (Fiddler/Wireshark) pour confirmer l'audit de télémétrie
1. ⏳ Remplacer Live Preview (télémétrie Microsoft à clé fixe) par une alternative sans collecte

# 2026.12.0.9
1. ✅ `package-lock.json` régénéré avec npm 10 : celui de npm 11 faisait échouer `npm ci` sur GitHub (Node 22). Étiquette `v2026.12.0` reposée, rien n'avait été publié.

# 2026.12.0.8
1. ✅ Publication 2026.12.0 préparée : version, CHANGELOG daté du 16 décembre 2026.
1. ✅ Ajout de `ms-vscode.cpptools-extension-pack` au pack.
1. ✅ Flux `publier.yml` : étape Open VSX (Trusted Publishing) après le Marketplace, `ovsx` 1.3.0 exacte.
1. ✅ `.vscodeignore` : `Erreur.txt` réellement exclu (la casse était fausse).
1. ℹ️ Open VSX refuse le Trusted Publishing tant que l'extension n'y existe pas : première version à déposer à la main.
1. ℹ️ Absents d'Open VSX : Pylance, C/C++ Extension Pack, Power Header, Algorithme Français (signalé dans le README).

# 2026.10.1.7
1. ✅ `.vscodeignore` : `.vs/` et `erreur.txt` exclus du paquet.
1. ✅ `image/Snippet.gif` refait : 46 Mo → 2,4 Mo (débruitage temporel `hqdn3d`, couleurs arrondies, palette globale 24 couleurs, images dupliquées fusionnées ; 912×484 et durée conservées).

# 2026.10.1.6
1. ✅ Publication par Trusted Publishing (OIDC), plus aucun PAT : flux `.github/workflows/publier.yml` (étiquette `v<version>`, environnement `marketplace`, Marketplace seulement).
1. ✅ `scripts/publier.mjs` + script npm `publier` : vérifie, pose et envoie l'étiquette ; `--dry-run` construit le `.vsix`. Garde-fou CHANGELOG adapté au format `##### [version]`.
1. ✅ `@vscode/vsce` 4.1.1 exacte en devDependency (OIDC avec `api-version=7.2-preview.1`).
1. ✅ `.vscodeignore` : `.github/`, `scripts/`, `CLAUDE.md`, `Todo.md` exclus du paquet.
1. ✅ `CLAUDE.md` : section « Publication — Trusted Publishing, AUCUN PAT ».
1. ⏳ Frank : politique Trusted Publishing sur la Marketplace (éditeur electropol-fr : `FrankSAURET/abriand-sin`, `publier.yml`, environnement `marketplace`).
1. ℹ️ `abriand-sin-0.4.6.vsix` traîne à la racine (non suivi, ignoré par git) : laissé en place.

# 2026.10.0.4
1. ✅ Seuil de reconfiguration passé à 2026.10.0 : la télémétrie `off` est réappliquée à la mise à jour.
1. ✅ CHANGELOG daté du 18 octobre 2026 (publication préparée, non publiée). `version` = 2026.10.0.
1. ℹ️ Aucune traduction à faire : projet monolingue français. `comment-translate` n'est pas dans ce pack.

# 2026.9.0.3
1. ✅ Audit de télémétrie du pack et de ses extensions (analyse statique) — classement RGPD fait en conversation.
1. ✅ README : section « Confidentialité et données personnelles » (réglage global `telemetry.telemetryLevel: off` écrit par « configurer », connexions réseau, draw.io en ligne, information des élèves).
1. ✅ CHANGELOG : section `2026.10.0 (prochaine publication)`, ligne PyQt Integration déplacée dedans.
1. ℹ️ Audit abriand-it-2i2d / abriand-snt : aucune télémétrie. it-2i2d ne fait que fixer l'interpréteur Python. snt installe `pillow folium` via pip. Le pack it-2i2d inclut `comment-translate` (envoie les commentaires survolés au service de traduction choisi ; ici DeepL) et `color-manager` (aucun réseau).

# 2026.8.0.1
1. ✅ Aucune traduction de ce projet, il reste en français uniquement — ajouté aux contraintes locales (`CLAUDE.md` à la racine).
1. ✅ Passage au calver : `version` = `2026.8.0`, `buildNumber` = `2026.8.0.1`.
1. ✅ Ajout de `electropol-fr.drawio-diagrams-editor` à l'`extensionPack`.
1. ℹ️ `electropol-fr.arduino-vscode-ide` était déjà ajouté (travail non commité de la session précédente) — conservé et documenté.
1. ✅ Mise à jour du README : description + section « Extensions dans ce pack » remise à jour (IntelliCode retiré, Colored Theme / Path Intellisense / Algorithme Français / Raspberry Pi Pico / Kablix / Arduino / draw.io ajoutés).
1. ✅ Mise à jour du CHANGELOG (entrée `2026.8.0` remplaçant la `0.4.8`).
