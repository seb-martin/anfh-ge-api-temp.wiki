Le modèle de branchement utilisé sur le projet est fortement inspiré du modèle proposé par V. Driessen dans son article [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/).

L'incrémentation des numéros de version suit les règles de la gestion sémantique de version. Lisez [semver.org](http://semver.org/lang/fr/).

## Branches de `origin`

Le référentiel Git `origin` (ie [seb-martin/anfh-ge-api-temp](https://github.com/seb-martin/anfh-ge-api-temp)) comporte deux branches :

- La branche `master` est la branche de production.
- La branche `develop` est la branche comprenant les développements **aboutis**

## Branches locales

Localement, les développeurs crée des branches à partir de l'une des branches de `origin`. Les branches créées localement par les développeurs peuvent être de trois types :

- *Feature Branch* : Branche pour ajouter au projet une nouvelle fonctionnalité, une amélioration, ...
- *Release Branch* : Branche `release-*` de préparation d'une nouvelle version
- *Hotfix Branch* : Branche `hotfix-*` corrective d'une version en production

## Clone

Les développeurs doivent cloner le projet depuis GitHub.

```sh
git clone https://github.com/seb-martin/anfh-ge-api-temp.git
cd anfh-ge-api-temp
```

La branche par défaut est `develop`.

## Feature Branch

Les développeurs sont invités **à ne pas travailler directement sur la branche `develop`** mais sur une branche spécifique.

### Créer une branche spécifique

```sh
git checkout -b maFonctionalite develop
```

### Rebaser

Lorsque l'on travaille sur une branche spécifique, des mises à jour de la branche `develop` peuvent avoir lieux.
Il convient alors de *rebaser* sa branche spécifique (ie raccrocher la branche spécifique sur le dernier commit de la branche `develop`).

```sh
git stash
git checkout develop
git pull
git checkout maFonctionnalite
git rebase develop
git stash pop
```

### Incorporer la branche spécifique

Une fois le développement de la fonctionnalité terminée, la branche spécifique doit être incorporée à la branche `develop`, puis supprimée. La branche locale `develop` doit ensuite être "poussée" sur `origin/develop`.

```sh
git checkout develop
git merge --no-ff maFonctionalite
git branch -d maFonctionalite
git push origin develop
```

### Travailler avec une branche spécifique partagée

On peut vouloir travailler sur une branche spécifique *partagée*, existante sur GitHub. Voir [Merging Development Branches into Master](https://github.com/geodynamics/specfem3d/wiki/Merging-Development-Branches-into-Master) pour les commandes `git` permettant de gérer la branche distante.

```sh
git push origin --delete maFonctionalite
```

## Release Branch

Une branche `release-*` est une branche intermédiaire entre la branche `develop` et la branche `master`.

### Créer une branche `release-*`

```sh
git checkout -b release-1.2 develop
```

### Augmenter le numéro de version

Chacune des commandes suivantes permettent de *bumper* le numéro de version dans les fichiers du projet et *commiter* les changements dans le référentiel Git local.

```sh
gulp bump-patch
gulp bump-minor
gulp bump-major
gulp bump-version --version 1.2
```

### Incorporer la branche `release-*` à la branche `master`.

Les commandes suivantes permettent d'incorporer la branche `release-*` à la branche `master`, d'étiqueter la version et de *pousser* les modifications sur `origin/master`.

```sh
git checkout master
git merge --no-ff release-1.2
gulp tag
git push --follow-tags
```

### Incorporer la branche `release-*` à la branche `develop`.

Les commandes suivantes permettent d'incorporer la branche `release-*` à la branche `develop` et de *pousser* les modifications sur `origin/develop`.

```sh
git checkout develop
git merge --no-ff release-1.2
git push
```

### Supprimer la branche locale `release-*`.

```sh
git branch -d release-1.2
```

## Hotfix branch

Une branche `hotfix-*` permet de corriger un bug découvert en production.

### Créer une branche `hotfix-*`

```sh
git checkout -b hotfix-1.2.1 master
# Fixer le bug, *commiter* les modifications
```

### Incrémenter le numéro de version `patch`

```sh
gulp bump-patch
```

### Incorporer la branche `hotfix-*` à la branche `master`

```sh
git checkout master
git merge --no-ff hotfix-1.2.1
gulp tag
git push --follow-tags
```

### Incorporer la branche `hotfix-*` à la branche `develop`

```sh
git checkout develop
git merge --no-ff hotfix-1.2.1
git push
```

### Supprimer la branche `hotfix-*`

```sh
git branch -d hotfix-1.2.1
```
