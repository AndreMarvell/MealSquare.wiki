# Guide d'installation : Déploiement sur un serveur


Ce guide d'installation vous guidera dans le déploiement de l'application sur un serveur de production, de préférence un serveur dédié ou un serveur mutualisé avec un accès SSH.

## Prérequis

Ce tutoriel suppose que : 
- Vous avez les droits d'accès en SSH sur le serveur
- Vous avez un nom domaine, ou une adresse IP qui pointe vers le dossier qui contiendra le projet
- Vous avez bien entendu déjà réalisé un fork du projet et qu'il est disponible sur votre machine locale

## 1. Installation & Mise en place de Capifony

Pour pouvoir déployer l'application sur les serveurs de production afin qu’elle soit disponible à l’ensemble des internautes, nous utiliserons l'outil Capifony.

![Capifony](http://www.disko.fr/wp-content/uploads/2014/04/disko-capifony-cover.jpg)

*Capifony est un outil destiné à l'industrialisation des déploiements d'applications sur des serveurs distants via SSH. Capifony nous permet donc de gérer très facilement le déploiement de notre application Symfony.*

- Tout d'abord installez Capifony

``` linux
gem install capifony
```

- Ensuite placez vous à la racine du dossier qui contient le projet forké et initialisez capifony. Cette manip créera un fichier ***Capfile*** à la racine du projet et un fichier ***deploy.rb*** dans le dossier *config*.

``` linux
cd chemin/vers/le/projet
capifony .
```


***NB:*** Pour plus d'informations sur Capifony, visitez le site officiel : [Capifony.org](http://capifony.org/)

## 2. 