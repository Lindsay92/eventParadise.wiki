Link between the back and the front

fetch('http://example.com/movies.json')
  .then((response) => response.json())
  .then((data) => console.log(data));

EventController étant ma table principale qui récupère mes clés étrangères de location et topic.

Lors de la création de ces clés étrangères, j'ai fait une création manuelle de mes ID. De ce fait, pour la récupération de mes données par mon controller event je ne mentionne pas de type objet _Location Location_ et _Topic Topic_ mais **Long Location** et **Long Id** car je récupère les id et pas les objets.

DTO :  il n'y a pas d'id ou encore de createdAt/updatedAt car ceux sont des inputs
Qu'est-ce qu'un DTO : un client-serveur, une projection (postman) ou une interface (java). Le DTO évite d'exposer les entités. View est aussi un DTO
represents the model sent from or to the API client.

=> Therefore, the small differences are either to pack together the request sent to the server or optimize the response of the client.

Dans la base de données : NUMERIC(précision, échelle)

précision: nbr de chiffre au total

échelle: nbr de  chiffre après la virgule

A quoi sert package service et package serviceImpl.java ??????

