## 1. Nouveau workspace
Spring Initializr
* New -> other -> spring boot -> spring starter project
* Nom: Maven -> Java version 11
* Groupe: co.simplon.nomChoisi 
* Description: description du projet en quelques mots
* Package: identique à Groupe
* NEXT
* version spring boot : 2.7.6 + ajout "**spring web**"
* NEXT -> FINISH
* => Lancement de spring boot afin de vérifier si le projet est correctement configuré

## 2. Configuration de Git
* Sur windows explorer: création d'un dossier
* Sur Eclipse: Clique droit -> refactor -> move dans le nouveau dossier créé

## 3. Identification des entités et propriétés, clés primaires et clés secondaires

## 4. Création du dossier db qui sera dédiée aux fichiers SQL de PostgreSQL (2 possibilités)
1. Via Eclipse
* new -> others -> General -> project 
* NEXT
* Nom du dossier (ex: profiles-db)
* FINISH

2. Via Windows Explorer
* création du dossier db dans Windows Explorer
* Faire un import depuis Eclipse

=> Plus d'informations: https://github.com/Lindsay92/eventParadise/wiki/Dossier-DB

## 5. Création des fichiers SQL dans le nouveau dossier db créé ci-dessous
* Création d'un fichier sql : schema.ddl.sql
* Création d'un fichier sql: data.dml.sql

Création de ma base de données avec postgresql 

=> Plus d'information: https://github.com/Lindsay92/eventParadise/wiki/PostgresSQL-(Eclipse)

## 6. Configuration de pom.xml
* Clique droit -> spring -> add starters
* Ajout des dépendances : **Validation, PostgreSQL, Spring Data JPA** (+ Spring web ajouté lors de la configuration du projet)

_(JPARepository: extension d'un repository de Spring)_

## 7. Création des entités avec les annotations

## 8. Création des DTO
* DTO _create et update_ en Classe 
* View en Interface

## 9. Création du Repository 
* Création d'une Interface

## 10. Création de Services
* ex: ProfileService en _Interface_
* ex: ProfilesServiceImpl en _Classe_

## 11. Création des Controllers




