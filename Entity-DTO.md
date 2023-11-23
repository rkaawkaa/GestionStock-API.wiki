<br><br>
# 1. Dossier ENTITY :

Le fichier **"borrow.php"** définit une entité Borrow (emprunt) pour l'application. Cette entité est utilisée pour enregistrer les emprunts de matériel. Elle contient des informations sur l'emprunteur, le matériel emprunté, la période d'emprunt et les accessoires éventuels. Le fichier contient également des annotations pour l'intégration avec API Platform, telles que la définition de routes et de contrôleurs pour les opérations RESTful.
<br><br>
Le fichier **"borrower.php"** définit une entité Borrower (emprunteur) pour l'application. Cette entité est utilisée pour enregistrer les informations sur les emprunteurs, telles que leur nom, prénom et groupe. Le fichier contient des annotations pour l'intégration avec API Platform, telles que la définition des opérations RESTful.
<br><br>
Le fichier **"material.php"** définit une entité Material (matériel) pour l'application. Cette entité est utilisée pour enregistrer les informations sur le matériel, telles que le nom, l'état et les détails. Le fichier contient également des annotations pour l'intégration avec API Platform, telles que la définition des opérations RESTful et l'utilisation de filtres pour la recherche de matériel.
<br><br>
**En résumé**, ces fichiers définissent les entités de l'application et permettent leur intégration avec API Platform pour la création d'API RESTful. Ils sont utilisés pour stocker et récupérer les données de l'application en relation avec les emprunts et les matériaux empruntés.<br><br><br>

# 2. Le dossier DTO:
<br><br>
**BorrowedMaterial** représente les informations sur un matériel emprunté telles que son identifiant, son nom, son état, ses détails, le prénom, le nom et le groupe de l'emprunteur, les accessoires empruntés, et les dates de début et de fin d'emprunt. Cette classe est utilisée pour transmettre ces informations entre les différentes parties du projet.
<br><br>
**MaterialInput** est utilisée pour stocker les informations nécessaires pour créer un emprunt. Elle comprend les dates de début et de fin d'emprunt, l'identifiant du matériel emprunté, une liste d'accessoires empruntés, l'identifiant de l'emprunteur (optionnel), le prénom, le nom et le groupe de l'emprunteur (optionnels), l'état et les détails du matériel (optionnels). Cette classe est utilisée pour faciliter la création d'emprunts en fournissant toutes les informations nécessaires.
<br><br>
**InQueueMaterial** représente les informations sur un matériel en attente de retour, telles que son identifiant, son nom, son état, ses détails, le sous-état, le commentaire de retour et la date de retour. Cette classe est utilisée pour transmettre ces informations entre les différentes parties du projet.
<br><br>
**ReturnMaterialRequest** est utilisée pour stocker les informations nécessaires pour enregistrer le retour d'un matériel emprunté. Elle comprend l'identifiant du matériel, l'état et les détails du matériel, le commentaire de retour et la date de retour. Cette classe est utilisée pour faciliter le processus de retour en fournissant toutes les informations nécessaires..<br><br>
Les classes DTO (Data Transfer Object) sont utilisées pour transporter des données entre différents composants du code sans altérer les entités de la base de données, améliorant ainsi la flexibilité et la sécurité de l'application.
<br><br>
**Retour à la page Home en cliquant [ici](home)**