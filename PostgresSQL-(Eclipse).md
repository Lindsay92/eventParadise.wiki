**Mise à jour du fichier "application properties".**

![image](https://user-images.githubusercontent.com/88188227/217352346-0c6bde5f-cab6-4aa2-9630-6c99de2e9f21.png)

* Création de ma base de données avec **postgresql**
* Clique droit => show in local Terminal => Git Bash
* psql -U postgres + mot de passe
* create database _nomdelabasededonnées_
* \l apparition des bases de données
* \c _nomdelabasededonnées_ connexion à ma base de données
* \i schema.ddl.sql: import de mon schéma
* \i data.dml.sql: import de mes données
* \d voir la table
* select * from _nomdelatable_;
* test Postman pour post => si tout ok apparition dans la console les datas