1. Nouveau workspace

* New -> spring statrer project
* Nom: Maven -> Java version 11
* Groupe: co.simplon.nomChoisi 
* Description: description du projet en quelques mots
* Package: identique à Groupe
* NEXT
* version spring boot : 2.7.6 + ajout "**spring web**"
* NEXT -> FINISH
* => Lancement de spring boot afin de vérifier si le projet est correctement configuré

2. Configuration de Git
* Sur windows explorer: création d'un dossier
* Sur Eclipse: Clique droit -> refactor -> move dans le nouveau dossier créé

3. Identification des entités et propriétés

4. Création de la base de données PostgreSQL
* new -> others -> General -> project 
* NEXT
* Nom du dossier (ex: profiles-db)
* FINISH

5. Création de la base de données
* Création d'un fichier sql : schema.ddl.sql
* Création d'un fichier sql: data.dml.sql

6. Configuration de pom.xml
* Clique droit -> spring -> add starters
* Ajout : Validation, PostgreSQL, Spring Data JPA (+ Spring web ajouté lors de la configuration du projet)

(JPARepository: extension d'un repository de Spring)

7. Création des entités avec les annotations

8. Création des DTO => DTO en classe et View en Interface

9. Création du Repository => création d'Interface

10. Création de Services => ex: ProfileService en Interface et ProfilesServiceImpl en Classe

11. Création des Controllers

12. Création de ma base de données avec postgresql
Clique droit 