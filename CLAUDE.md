# Contraintes locales — abriand-sin

## Langue
- **Projet monolingue français.** Aucune traduction, aucune localisation.
- Pas de fichiers `l10n`/`i18n`, pas de `package.nls.*.json`, pas de README ni de docs traduits.
- La règle globale « traductions avant publication » ne s'applique pas ici : il n'y a rien à traduire.
- Toutes les chaînes d'interface, la doc et le CHANGELOG restent en français.

## Versions
- Calver conforme aux règles globales : `version` publique `ANNÉE.MOIS.incrément`, `buildNumber` à 4 segments.
- Le compteur de `buildNumber` ne repart jamais à zéro.

## Publication
- Publisher : `electropol-fr`.
- Aucune publication ni build `.vsix` sans accord explicite de Frank.

## Publication — Trusted Publishing, AUCUN PAT (depuis le 02/12/2026)
Le PAT Marketplace est **supprimé** : plus de publication depuis le poste (`vsce publish` en local est mort). La seule voie : une étiquette `v<version>` déclenche [publier.yml](.github/workflows/publier.yml) (GitHub Actions, OIDC), qui publie sur le Marketplace PUIS sur Open VSX (ajouté le 16/12/2026).
1. « On prépare la publication » : version calver du jour dans package.json et le lock, CHANGELOG daté (titre `##### [<version>] - <date>` sous `## Released`), todo, construction, enregistrement + envoi sur `master`.
2. « Publie » : `npm run publier` (vérifie CHANGELOG, enregistrement envoyé, étiquette libre, puis pose et envoie `v<version>`). `npm run publier -- --dry-run` construit le `.vsix` sans rien poser.
3. Frank approuve : Actions → le travail → **Review deployments** → `marketplace`. Je surveille (`gh run watch <id>`), puis vérifie en ligne : `npx @vscode/vsce show electropol-fr.abriand-sin` et `curl https://open-vsx.org/api/electropol-fr/abriand-sin/<version>` (200). Compter ~12 min entre « Published » et l'affichage.
4. Échec avant publication → corriger, retirer l'étiquette (`git push origin :v<version>` + `git tag -d`) et la reposer. Relance sans risque : `--skip-duplicate`. Open VSX seul en échec → vérifier d'abord avec `curl` si la version est en ligne, sinon « Re-run jobs ».
- **Open VSX, première version** : le Trusted Publishing y est refusé tant que l'extension n'existe pas. Frank dépose le `.vsix` (artefact du travail GitHub) sur open-vsx.org, puis déclare la politique (`FrankSAURET/abriand-sin`, `publier.yml`, `marketplace`).
- **`@vscode/vsce` ≥ 4.1.1** obligatoire : la 4.0.0 envoie l'échange OIDC sans `api-version` (400 de la Marketplace). Version figée exacte dans package.json, comme `ovsx` (1.3.0, gère `--trusted-publishing`).
- **`package-lock.json` : le régénérer avec npm 10** (`npx -y npm@10 install --package-lock-only`), version de GitHub (Node 22). Celui de npm 11 peut faire échouer `npm ci` (« Missing … from lock file »). Contrôle avant l'étiquette : `npx -y npm@10 ci --dry-run`.
- Le garde-fou CHANGELOG (script et flux) lit le premier titre `##`…`#####` autre que `Released` : il est adapté au format de ce projet.
