1. Comment factoriser le mapping de l'ID ?

=> Ce n'est pas la responsabilité de Java d'assigner l'ID mais la base de données.

* Procédure:
> Dans l'entité, disparition de l'ID et des getters/setters

> Création d'une classe avec _extends AbstractEntity_ (nom par convention)

> Ajout de l'annotation @MappedSuperClass qui contient des éléments de mapping

* Pourquoi l'héritage ? 
> Il permet de factoriser du code dans les classes parents et bénéficier d'une implémentation déjà existante. 

> Il s'agit de spécialiser un comportement en redéfinissant une méthode.

* Classe abstraite ne peut pas être directement instanciée

* Domaines/objets métiers = abstraction/simplification de la réalité


2. Niveau de visibilité en Java
4 niveaux de visibilités en Java mais 3 mots clés
* package visible = no keyword = package default (permet à une variable ou à une méthode d'être vue par toutes les méthodes d'une classe ou d'autres classes faisant partie du même package)
* public (accessible depuis n'importe où dans l'application)
* private (accessible à l'intérieur de la classe)
* protected

Avec le package visible plus besoin d'avoir un **setId**

C'est la base de données qui doit s'occuper de la valeur du prochain ID.

Que faire du **setId **?
1. _Mauvais pratique_: supprimer ou ne pas mettre le **setId**. En revanche, si une autre personne ne connaît pas cette procédure, il pourrait ajouter le **setId **ce qui engendra des erreurs dans l'application.

2. _Bonne pratique_: ajouter la méthode, la déclarer mais ne pas la rendre accessible en la mettant en privée + ajout d'un commentaire comme **//prevent from accidental assignment (set by DB)**

Le commentaire ajoute une plus value.

ATTENTION: l'approche de factoriser le mapping de l'ID dans une classe abstraite
* ne se fait pas par défaut
* ne se fait pas dans tous les projets
* nécessite une justification

