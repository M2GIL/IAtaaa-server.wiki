# Conventions

## Messages de commit 

Utilisation des messages de commit [Angular](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit).

## Pull Request

Pour développer sur ce projet, tu dois créer une branche avec le nom de ta feature. Par exemple, si tu développes la feature de *login*, ta branche s'appellera `feature/login`. Ensuite, tu push cette branche et tu crées une Pull Request depuis cette branche dans la branche `develop`. La branche `master` elle, n'est utile que pour la version stable.

## FAQ

### Comment je fais pour créer une nouvelle branche depuis `develop` ?

Pour créer une branche depuis `develop`, utilise les commandes suivantes :

```sh
git checkout develop # Permet de se mettre sur develop
git fetch            # Permet de mettre à jour ton dépôt local
git merge            # Permet de merge la branche distante correspondant à la branche locale sur laquelle tu es
git checkout -b feature/nom_de_ta_feature # Permet de créer la branche feature/nom_de_ta_feature depuis la branche sur laquelle tu te trouves
```

## Contact

Si tu as une question, n'hésite pas à contacter [@yoannfleurydev](https://github.com/yoannfleurydev)