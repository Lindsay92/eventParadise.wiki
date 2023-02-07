### 1/ Si création du dossier db dans Eclipse => signifie apparition du dossier dans Eclipse-Workspace

1. Procédure pour mettre le dossier en-dehors de workspace
* création du dossier db dans dossier Windows Explorer où il y a .git
* Faire un copier-coller d'Eclipse à ce nouveau dossier les fichiers sql => Eclipse fera le lien avec git
* Faire un import du dossier depuis Eclipse => sélectionner "General" => sélectionner "projects from folder or archive"
* Via directory, retrouver le dossier db dans le Windows Explorer
* FINISH
* Supprimer le dossier db via Eclipse
* Cocher la case avant de supprimer (case non coché lors de la suppression signifie suppression dans Eclipse mais pas dans le Workspace)

ou 

* si suppression sans avoir coché la case => aller dans le Workspace et faire copier-coller du dossier db dans le fichier où il y a git


### Apparition d'un fichier caché (ex: .project) (ce fichier de configuration ne doit pas être partagé)
* Dans Navigator (même si déprécié) => clique droit sur le nom du dossier (ex: skills-db)
* Création d'un fichier que j'appelle .gitignore
* Ajout dans le fichier .gitignore le nom du fichier à ignorer (ex: .project)

Sur Git, lors de l'initialisation (git add) apparition de .gitignore mais pas du fichier .project
=> le fichier sera donc bien ignoré


### 2/ Si création du dossier db dans Window Explorer => signifie non création via Eclipse

* Création du dossier dans dossier Windows Explorer où il y a .git
* Création des fichiers sql (data.dml.sql et schema.ddl.sql)








