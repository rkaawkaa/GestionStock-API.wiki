Le projet est organisé en plusieurs dossiers, chacun ayant une utilité spécifique. Voici une présentation de ces dossiers :
<br>
- **Dossier "src" :**<br>
Le dossier "src" est le cœur du projet, contenant tous les fichiers PHP nécessaires à son fonctionnement. Il est divisé en sous-dossiers :

- **Le dossier "DTO" :** contient les classes Data Transfer Object, qui sont des objets simples utilisés pour transférer des données entre les différentes parties du code.
- **Le dossier "Entity" :** contient les classes entité, qui représentent les objets stockés dans la base de données. Chaque classe entité correspond à une table dans la base de données.
- **Le dossier "Repository" :** contient les classes repository, qui permettent d'accéder aux données stockées dans la base de données.

- **Le dossier "state":** sert à gérer l'état des ressources du système. Il contient des classes qui implémentent l'interface "ProviderInterface" et "ProcessorInterface" pour fournir et/ou traiter l'état de ces ressources. Ces classes sont utilisées par API Platform pour récupérer l'état des ressources en fonction de leur utilisation dans le système.
<br><br>
**Le dossier vendor** est créé par Composer et contient toutes les dépendances du projet, telles que les bibliothèques externes.
<br><br>
**Le dossier public** contient tous les fichiers accessibles publiquement à partir du site web, tels que les fichiers CSS, JavaScript et les images.
<br><br>
**Le dossier ci et k8s** contient les configurations pour les tests de CI/CD et pour les déploiements sur Kubernetes.
<br><br>
**Le dossier migrations** contient les fichiers de migration de la base de données, qui sont utilisés pour gérer les modifications de la structure de la base de données et pour assurer la cohérence des données.
<br><br>
**Le dossier "config"** est utilisé pour stocker la configuration de l'application. Il contient des fichiers de configuration pour différents aspects de l'application, tels que la configuration de la base de données, la sécurité, les routes, les services, les paramètres globaux, les templates, etc.
<br><br><br>
Voici ici un schéma de notre base de données :<br>
![image](https://github.com/rkaawkaa/GestionStock-API/assets/88223901/98400dfb-138b-4648-9640-69f4a9a0c5f5)
<br><br><br>
**Retour à la page Home en cliquant [ici](home)**