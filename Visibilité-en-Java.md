# 4 niveaux de visibilités en Java mais 3 mots clés
package visible = no keyword = package default
public
private
protected

Avec le package visible plus besoin d'avoir un setId

C'est la base de données qui doit s'occuper de la valeur du prochain ID.

Que faire du setId:
mauvais pratique: supprimer ou ne pas mettre le setId. En revanche, si une autre personne ne connaît pas cette visibilité, il pourrait ajouter le setId ce qui engendra des erreurs dans l'application
bonne pratique: ajouter la méthode, la déclarer mais ne pas la rendre accessible en la mettant en privée + ajout d'un commentaire comme //prevent from accidental assignment (set by DB)
le commentaire ajoute une plue value

