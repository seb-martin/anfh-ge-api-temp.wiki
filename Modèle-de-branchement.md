## Branches de `origin`

Le référentiel Git `origin` (ie [seb-martin/anfh-ge-api-temp](https://github.com/seb-martin/anfh-ge-api-temp)) comporte deux branches :

- La branche `master` est la branche de production.
- La branche `develop` est la branche comprenant les développements **aboutis**

## Branches locales

Localement, les développeurs crée des branches à partir de l'une des branches de `origin`. Les branches créées localement par les développeurs peuvent être de trois types :

- *Feature Branch* : Branche pour ajouter au projet une nouvelle fonctionnalité
- *Release Branch* : Branche de préparation d'une nouvelle release (ie version)
- *Hotfix Branch* : Branche de corrective pour une release en production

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


