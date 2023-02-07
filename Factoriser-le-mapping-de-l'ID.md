
1. Comment factoriser le mapping de l'ID ?

=> Ce n'est pas la responsabilité de Java d'assigner l'ID

* Procédure:
> Dans l'entité, disparition de l'ID et des getters/setters

> Création d'une classe avec _extends AbstractEntity_ (nom par convention)

* Pourquoi l'héritage ? 
> Il permet de factoriser du code dans les classes parents et bénéficier d'une implémentation déjà existante. 

> Il s'agit de spécialiser un comportement en redéfinissant une méthode.

* Classe abstraite ne peut pas être directement instanciée

* Domaines/objets métiers = abstraction/simplification de la réalité