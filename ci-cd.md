# 1. Dossier CI
Le fichier **./nginx/Dockerfile** crée deux images Docker distinctes. La première image, nommée "php", est basée sur l'image Docker "cirdan/sae2022-php:latest" et ajoute des fichiers à l'image en installant les dépendances nécessaires à l'exécution d'une application Symfony, tels que des fichiers de configuration, des migrations, et des assets. Ensuite, il défini la variable d'environnement APP_ENV à "prod" pour l'environnement de l'application.
<br><br>
La seconde image Docker, nommée "nginx", est basée sur l'image Docker "cirdan/sae2022-nginx:latest" et ajoute le contenu du répertoire "public" de l'image Docker "php" au répertoire "/var/www/html" de l'image Docker "nginx". Ensuite, il ajoute un fichier de configuration Nginx par défaut pour servir l'application Symfony. Cette image utilise également la variable d'environnement APP_ENV définie précédemment pour l'environnement de l'application.
<br><br>
Le fichier **./nginx/nginx.default.conf** est un fichier de configuration pour le serveur web qui hébergera notre api.
<br><br><br>
Le fichier **./php/Dockerfile** est un script Dockerfile qui décrit les instructions pour construire une image Docker pour une application PHP.

Les instructions copient les fichiers de l'application dans le répertoire de travail de l'image, créent un répertoire "var" avec des permissions étendues, écrivent un fichier ".env.local" avec la valeur "APP_ENV=prod", puis installent les dépendances du projet avec Composer. Ensuite, les commandes Symfony "assets:install" et "cache:clear" sont exécutées pour installer les assets et effacer le cache de l'application.

En somme, ce Dockerfile permet de créer une image Docker optimisée pour l'exécution d'une application PHP en production.

# 2. Dossier k8s
Le fichier **deployment.yaml** est une spécification Kubernetes dans le format YAML pour le déploiement d'une application appelée "kiosquiut-api-groupe-3" avec une image PHP et une image NGINX. Il définit un déploiement avec une réplication d'une seule instance et utilise un sélecteur d'étiquettes pour associer le pod à une application. La section "template" spécifie les conteneurs qui doivent être déployés, et chacun est configuré avec une image, un nom, et des variables d'environnement. Le conteneur PHP est configuré pour exécuter des commandes après son lancement pour donner les permissions nécessaires et effectuer des migrations de base de données. Le conteneur NGINX est simplement configuré avec son image et son nom. Un secret d'authentification est également inclus pour tirer l'image du registre GitLab.

Le fichier **ingress.yaml** est une spécification Kubernetes dans le format YAML pour créer une entrée dans le routeur d'ingress pour le service "kiosquiut-api-groupe-3-ip-service". Il définit une règle qui associe l'hôte "kiosquiut-api-groupe-3.k8s.iut-larochelle.fr" avec ce service. Le chemin est configuré pour accepter toutes les URL qui ont un préfixe correspondant à "/", et il définit un backend avec le nom du service et le numéro du port où il doit être redirigé. L'entrée d'ingress utilise la classe "nginx" pour la gestion du trafic.

Le fichier **service.yaml** est une spécification Kubernetes dans le format YAML pour créer un service appelé "kiosquiut-api-groupe-3-ip-service". Il définit le type de service comme "ClusterIP", ce qui signifie que le service est accessible uniquement à l'intérieur du cluster Kubernetes. Le sélecteur d'étiquettes est configuré pour rechercher tous les pods associés à l'application "kiosquiut-api-groupe-3", qui sont ensuite utilisés pour fournir un équilibrage de charge entre eux. Le service écoute sur le port 80 et redirige le trafic vers le port 80 du conteneur cible via l'option "targetPort". Il utilise également un nom de port "http" pour faciliter la référence dans d'autres parties de la configuration.

**Retour à la page Home en cliquant [ici](home)**