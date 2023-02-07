### Exemple _category _et _kind_
* Création de l'entité _kind_ (important de mettre le nom au pluriel (_kinds_) dans l'annotation @Table)
* Mise à jour de l'entité _category_ en ajoutant _kind_ afin de faire le lien entre ces deux entités
* Mise à jour des fichiers sql (schema.ddl.sql et data.dml.sql) en ajoutant la **clé étrangère**
* Mise à jour du create DTO de category en ajoutant kind
* Création d'un repository KindRepository
* Mise à jour de create de _serviceImplementation_ de Category 