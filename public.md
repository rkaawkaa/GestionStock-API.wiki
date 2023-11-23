# 1. Le dossier public
Le dossier public est l'emplacement où tous les fichiers statiques tels que les fichiers CSS, JavaScript et les images sont stockés et accessibles au public via le serveur Web. Le contenu de ce dossier est accessible en tant que racine de l'URL de l'application, par exemple, si le nom de domaine est "example.com", le fichier "index.html" situé dans le dossier "public" sera accessible via "example.com/index.html". Le dossier "public" peut également contenir des fichiers de configuration tels que le fichier .htaccess, qui configure les règles de réécriture d'URL pour Apache. En résumé, le dossier "public" est la porte d'entrée pour les fichiers statiques d'une application Symfony.
# 2. Les autres fichiers à la racine du projet Symfony
Le fichier **.env** sert à stocker des variables d'environnement telles que les clés secrètes, les identifiants de connexion à la base de données, les paramètres SMTP, etc. Ces variables sont ensuite utilisées pour initialiser les paramètres de configuration nécessaires dans le projet.
<br><br>
Le fichier **.gitignore** sert à indiquer quels sont les fichiers à ne pas commit sur le repo git.
<br><br>
Le fichier **.gitlab-ci.yml** est un fichier de configuration utilisé pour décrire les étapes de construction, de test et de déploiement automatisées qui doivent être exécutées à chaque fois qu'un commit est effectué sur la branche associée. Ce fichier est utilisé par l'outil de CI/CD (Continuous Integration/Continuous Deployment) de GitLab pour automatiser le processus de construction et de déploiement du projet.
<br><br>
Le fichier **composer.json** est un fichier de configuration pour décrire les dépendances du projet ainsi que les scripts et les autoloaders associés. Il est utilisé par l'outil de gestion de dépendances Composer pour installer et mettre à jour les bibliothèques et les packages nécessaires au projet
<br><br>
Le fichier **docker-compose.yml** est un fichier de configuration Docker Compose utilisé pour créer et configurer des conteneurs Docker pour un projet Symfony.

Il contient trois services, symfony, db et nginx, correspondant respectivement à un conteneur PHP, un conteneur MySQL et un conteneur Nginx.

Le service symfony est construit à partir d'une image Docker personnalisée définie dans le Dockerfile ./docker/php/Dockerfile, et monte le répertoire courant .:/var/www/html en tant que volume pour permettre l'accès aux fichiers du projet Symfony.

Le service db utilise l'image Docker Mariadb et expose le port 9978 pour permettre l'accès à la base de données.

Le service nginx utilise l'image Docker Nginx personnalisée cirdan/sae2022-nginx:latest et expose le port 9979 pour permettre l'accès au serveur web.

Enfin, le fichier définit également un réseau Docker dwcs utilisé pour connecter les différents services ensemble.
<br><br>
**Retour à la page Home en cliquant [ici](home)**