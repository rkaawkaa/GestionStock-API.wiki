Les fichiers de Repository sont utilisés pour récupérer et persister des entités dans la base de données. Ils utilisent Doctrine et contiennent des méthodes pour effectuer des opérations CRUD sur les entités correspondantes. Les méthodes save() et remove() sont utilisées pour persister ou supprimer des entités. Les méthodes findBy() et findOneBy() sont utilisées pour rechercher des entités en fonction de critères spécifiques. Ces fichiers sont liés aux entités correspondantes dans le dossier Entity via l'injection de dépendances dans leur constructeur.
<br><br>
Ainsi, pour chaque fichier Entity de notre projet, nous avons un fichier Repository associé.
<br><br>
**Retour à la page Home en cliquant [ici](home)**