# release-please-test

Bac à sable pour tester [release-please](https://github.com/googleapis/release-please) avec des fichiers texte. La version est rangée dans `version.txt` (type de release `simple`), et chaque release met à jour `CHANGELOG.md`.

## Releases stables

Les PR vers `main` sont squashées : le titre de la PR (ou le message du commit, si la PR n'en a qu'un) doit suivre les [Conventional Commits](https://www.conventionalcommits.org/).

- `fix:` donne une version patch (0.2.1 → 0.2.2).
- `feat:` donne une version mineure (0.2.2 → 0.3.0) ; tant qu'on est sous la 1.0, `feat!:` aussi.
- `chore:`, `ci:`, `docs:` ne déclenchent pas de release.

release-please ouvre ou met à jour une PR « release X.Y.Z » ; la merger crée le tag, la release GitHub et met à jour `version.txt` et `CHANGELOG.md`.

## Pré-versions (alpha, beta)

Les pré-versions se font sur une branche `next`, qui n'existe que le temps d'un cycle. Pendant ce temps, `main` continue de sortir des versions stables. Le workflow release-please tourne sur les deux branches, chacune avec sa propre config et son propre manifeste.

### 1. Démarrer l'alpha

Créer `next` depuis `main`, puis ouvrir vers `next` une PR avec **un seul commit** `feat:` qui ajoute dans `release-please-config.json` :

```json
"versioning": "prerelease",
"prerelease": true,
"prerelease-type": "alpha",
"release-as": "X.Y.0-alpha.1"
```

`release-as` fixe le numéro mais ne déclenche rien à lui seul : il faut un `feat:` ou un `fix:` dans la même PR. Merger ensuite la PR de release `X.Y.0-alpha.1`.

### 2. Retirer `release-as`

Juste après la release, avant toute autre PR vers `next`, une PR `chore:` qui retire `release-as`. Sans ça, release-please repropose la même version. Ensuite, chaque `fix:` ou `feat:` donne `alpha.2`, `alpha.3`…

### 3. Reporter un fix sorti en stable

Si `main` sort une version pendant le cycle, merger `main` dans `next` avec un vrai merge commit (pas un squash), poussé directement sur `next` :

- `version.txt` et `.release-please-manifest.json` : garder les valeurs de `next` ;
- `CHANGELOG.md` : garder les entrées des deux côtés, par numéro de version décroissant.

release-please propose alors une nouvelle alpha qui contient le fix.

### 4. Passer en beta

Même principe qu'au démarrage : une PR vers `next` avec un `feat:` ou un `fix:` qui passe `prerelease-type` à `beta` et ajoute `release-as: X.Y.0-beta.1`, puis une PR qui retire `release-as`.

### 5. Sortir la stable

`main` n'accepte que le squash et ne doit pas recevoir la config de pré-version. Depuis `main` :

```sh
git switch -c release/X.Y.0
git merge --squash origin/next
git checkout origin/main -- release-please-config.json .release-please-manifest.json version.txt
git commit -m "feat: release X.Y.0"
```

Ouvrir la PR vers `main` avec le titre `feat: release X.Y.0` et, dans sa description, la liste des vrais changements du cycle, pour que le changelog ne contienne pas que « release X.Y.0 » :

```
BEGIN_COMMIT_OVERRIDE
feat: ... (#16)
fix: ... (#19)
END_COMMIT_OVERRIDE
```

Ne pas y remettre les fix déjà sortis en stable pendant le cycle. Merger sans toucher à la description, puis merger la PR de release `X.Y.0`.

### 6. Fermer le cycle

Supprimer les branches `next` et `release-please--branches--next`. Les tags et les releases alpha et beta restent sur GitHub.

## Versions de maintenance (0.2.x, 0.3.x…)

Pour continuer à corriger une ancienne version pendant que `main` avance, on utilise une branche `X.Y.x`. Le workflow release-please tourne sur toutes les branches `*.x`.

### 1. Créer la branche

Les branches `*.x` ont les mêmes protections que `main` (PR squashée, check `test`, pas de force-push ni de suppression) : seule la création se fait par un push direct, depuis le tag de la dernière version de la ligne, par exemple `v0.2.2` :

```sh
git push origin v0.2.2:refs/heads/0.2.x
```

Puis une PR `chore:` vers `0.2.x` qui :

- reprend le workflow de `main` (`git checkout origin/main -- .github/workflows/release-please.yml`), car GitHub lance celui de la branche poussée, et celui d'un vieux tag ne connaît pas forcément `*.x` ;
- ajoute `"versioning": "always-bump-patch"` dans `release-please-config.json` : même un `feat:` donne alors une 0.2.x, jamais une 0.3.0 qui existe déjà.

### 2. Sortir un correctif

Une PR `fix:` vers `0.2.x` donne une PR de release `0.2.3`. release-please repart du dernier tag présent dans l'historique de la branche et ignore les versions de `main`.

### 3. Reporter le correctif sur `main`

Cherry-pick du commit dans une PR vers `main`, en retirant le `(#xx)` de la PR d'origine du message, sinon le changelog pointe vers la mauvaise PR :

```sh
git switch -c fix/xxx origin/main
git cherry-pick <sha>
git commit --amend -m "fix: ..." -m "Reporté de la 0.2.x (#31)."
```

### À savoir

- GitHub marque comme « Latest » la release la plus récente : l'étape « Latest release » du workflow le remet sur la version stable la plus haute après chaque release. Une modification du workflow doit donc aussi être reportée, par PR, sur les branches `*.x` encore maintenues.
- Les changelogs divergent : celui de `0.2.x` liste la 0.2.3, celui de `main` non.
