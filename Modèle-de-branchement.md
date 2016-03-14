## Branches de `origin`

Le référentiel Git `origin` (ie [seb-martin/anfh-ge-api-temp](https://github.com/seb-martin/anfh-ge-api-temp)) comporte deux branches :

- La branche `master` est la branche de production.
- La branche `develop` est la branche comprenant les développements **aboutis**

## Branches locales

Localement, les développeurs crée des branches à partir de l'une des branches de `origin`. Les branches créées localement par les développeurs peuvent être de trois types :

- *Feature Branch* : Branche pour ajouter au projet une nouvelle fonctionnalité
- *Release Branch* : Branche de préparation d'une nouvelle release (ie version)
- *Hotfix Branch* : Branche corrective d'une release en production

## Clone

Les développeurs doivent cloner le projet depuis GitHub.

```sh
git clone https://github.com/seb-martin/anfh-ge-api-temp.git
cd anfh-ge-api-temp
```

La branche par défaut est `develop`.

## Feature Branch

Les développeurs sont invités **à ne pas travailler directement sur la branche `develop`** mais sur une *feature branch*.

Créer une feature branch

```sh
git checkout -b maFonctionalite develop
```

Une fois le développement de la fonctionnalité terminée, la *feature branch* doit être incorporée à la branche `develop`, puis supprimée, avant d'être "poussée" sur `origin/develop`.

```sh
git checkout develop
git merge --no-ff maFonctionalite
git branch -d maFonctionalite
git push origin develop
```

## Release Branch

Une *Release Branch* est une branche intermédiaire entre la branche `develop` et la branche `master`.

Créer une release branch

```sh
git checkout -b release-1.2 develop
```

Chacune des commandes suivantes permettent de *bumper* le numéro de version dans les fichiers du projet et *commiter* les changements dans le référentiel Git local.

```sh
./gulp bump-patch
./gulp bump-minor
./gulp bump-major
./gulp bump-version --version 1.2
```

Incorporer la branche `release-*` à la branche `master`.

Les commandes suivantes permettent d'incorporer la branche `release-*` à la branche `master`, d'étiqueter la version et de *pousser* les modifications sur `origin/master`.

```sh
git checkout master
git merge --no-ff release-1.2
gulp tag
git push --follow-tags
```

Incorporer la branche `release-*` à la branche `develop`.

Les commandes suivantes permettent d'incorporer la branche `release-*` à la branche `develop` et de *pousser* les modifications sur `origin/develop`.

```sh
git checkout develop
git merge --no-ff release-1.2
git push
```

Supprimer la branche locale `release-*`.

```sh
git branch -d release-1.2
```