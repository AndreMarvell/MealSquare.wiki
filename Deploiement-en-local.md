# Guide d'installation : Déploiement sur un serveur


Ce guide d'installation vous guidera dans le déploiement de l'application en local

## Prérequis

Ce tutoriel suppose que : 
- Vous avez les droits d'accès administrateur sur votre machine.
- Vous avez réalisé un fork du projet.

## 1. Installation & Mise en place du serveur Wamp (platefomre windows) ou Mamp (plateforme Mac) ou xampp (plateforme linux)

Pour pouvoir héberger l'application en local nous utiliserons l'outil Wamp .
![Wamp](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRkUMoZ-Av33q7vd0c_lfSTIgq16s0R7KZ6XKOmb4kG1v18_Z9p)

[Lien de téléchargement](http://www.wampserver.com/#wampserver-32-bits-php-5-5)

*WampServer est une plate-forme de développement Web sous Windows pour des applications Web dynamiques à l’aide du serveur Apache2, du langage de scripts PHP et d’une base de données MySQL. Il possède également PHPMyAdmin pour gérer plus facilement vos bases de données.*

### Installation

- Double-cliquez sur le fichier téléchargé et laissez vous guider. Tout est géré par l’installeur de WampServer. Par défaut, WampServer est livré avec les toutes dernières versions de Apache, MySQL et PHP.

- Une fois installé, vous  pourrez  ajouter  manuellement  des  versions supplémentaires  d’Apache,  PHP ou MySQL (Uniquement compilées VC9, VC10 ou  VC11).

- Chaque version de Apache, MySQL et PHP dispose de sa propre configuration et de ses propres fichiers (données pour MySQL).

### Utilisation

- Création automatique d’un répertoire « www » lors de l’installation (typiquement c:\wamp\www).
- Créez un sous répertoire pour votre projet et déposez-y vos fichiers PHP
- Cliquez sur le lien « Localhost » du menu de WampServer ou ouvrez votre navigateur préféré, et allez à l’adresse http://localhost
- Cliquer sur "phpMyAdmin"
- Créer la base de données "mealsquare"

## 2. Installation de NetBeans

Lien de telechargement[Netbeans](http://www.oracle.com/technetwork/java/javase/downloads/jdk-netbeans-jsp-142931.html)
      
## 3.Configuration de la variable d'environnement PHP 

Sélectionnez Ordinateur dans le menu Démarrer.
Choisissez Propriétés du système dans le menu contextuel.
Dans l'onglet Avancé, cliquez sur les paramètres système avancés.
Cliquez sur Variables d'environnement, puis, sous Variables système, recherchez la valeur PATH et cliquez dessus.
Dans la fenêtre d'édition, modifiez PATH en ajoutant l'emplacement de la classe à la valeur de PATH. Si l'élément PATH n'est pas disponible, vous pouvez ajouter une nouvelle variable et ajouter PATH en tant que nom et l'emplacement de la classe en tant que valeur.
Ouvrez à nouveau la fenêtre d'invite de commande "saisir cmd dans la barre de recherche de windows" et exécutez votre code php (exemple php).

## 4.Créer un compte Github et faire un Fork du projet Mealsquare.

## 5.Créer un clone du projet dans NetBeans

## Installez Git et configurer la variable d'environnement

## Parametrer composer et lancer l'install des vendors

## Creer les dossier uploads, temp, et media




