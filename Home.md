### Installation

1) Dépendance Débian : 
- apt-get install -y php5-mysql libapache2-mod-php5 mysql-server php5-mcrypt
- Activation rewrite : a2enmod rewrite
- Ajout de l'AllowOverride dans le fichier de configuration du site

2) Installation de l'application :
- Récupération des sources du projet
- Script SQL à executer : ./U3.sql
- Configuration de la base de données avec le projet : application\app\config\database.php
- Désactivation du mode Debug du projet : application\app\config\app.php
- Configuration du SMTP pour l'envoi de mails automatiques : application\app\config\database.php, attention, l'envoi de mail ne marche pas avec le proxy de l'université
- Configuration des propriétés de l'application : .\properties.ini . 

- Première connexion avec l'admin : mail -> admin@admin.fr, mot de passe : adminpwd. ATTENTION : Changer tout de suite votre mot de passe avec ce compte.

3) S'assurer du fonctionnement d'envoi de candidatures vers Redmine. Pour cela, il faut :
- Créer un utilisateur avec un mail valide
- Valider le compte de l'utilisateur de test en cliquant sur le lien de validation envoyé par mail OU modifier le valeur du champ "active" à 1 en base de données dans la table Utilisateurs
- Se connecter
- Cliquer sur "Dépôt de candidature"
- Remplir chaque champs dans "Informations", au moins un diplome, un stage et une pièce jointe (PDF), puis envoyer la candidature
- Se connecter avec le compte Admin, puis cliquer sur l'onglet "Gérer les candidatures"
- Voir le détail de la candidature créée juste avant
- Cliquer sur valider
- Vérifier que la candidature a bien été envoyée dans Redmine.

Si ce n'est pas le cas, c'est qu'il y a au moins une des propriétés relatives à Redmine du fichier properties.ini qui est fausse.

Informations complémentaires :
- Vous pouvez changer le contenu des mails automatiques dans application\app\views\emails.

