# Spring Framework et Spring Boot

Spring Framework et sa "surcouche" Spring Boot permettent de faciliter le développement en offrant des "briques" préconfigurées de fonctionnalités régulièrement utilisées dans les applications.

Pour chaque module de l'application (selon son utilité) pourra être créer via Spring Initializr (s'il s'agit d'un simple module ayant une fonction de librairie de classe, ce type de création ne sera pas nécessaire).

## En passant par le site Spring Initializr(https://start.spring.io/) :
Sélectionnez les options visibles ci-dessous

![image](https://github.com/MelvinCou/cash-manager/assets/148697711/9dd1520c-2641-43fb-b247-13524fce680a)

## En passant directement par l'IDE IntelliJ
Il faudra faire un clic droit sur le dossier du projet, et sélectionnez "New Module"

![image](https://github.com/MelvinCou/cash-manager/assets/148697711/466af33f-90b6-4e81-906d-83fb0876cdf7)

Voici l'écran de définition du module : 

![image](https://github.com/MelvinCou/cash-manager/assets/148697711/5c217732-54b9-4cb7-8ebf-f0b4cce5eea8)

La fenêtre suivante (Next) permet de sélectionner les dépendances.

## Choix des dépendances

En ce qui concerne les dépendances (à sélectionner sur la droite), en voici quelques unes qui peuvent être intéressantes pour l'application (liste loin d'être exhaustive) : 

* **Spring Web** : dépendance permettant de faire une application web ou une API REST et d'avoir un serveur Tomcat embarqué.
* **Spring Boot DevTools** : outil permettant un restart rapide d'une application et un LiveReload.
* **Lombok** : Librairie d'annotations permettant de réduire le code "répétitif" tel que les getters/setters.
* **Spring Security** : permet d'implémenter l'authentification et le contrôle d'accès dans l'application.
* **Spring Data JPA** : dépendance permettant d'utiliser l'ORM Hibernate avec sa surcouche Spring Data.
* **Database Drivers** : pour se connecter à une base de données, Spring a besoin du driver de cette base de données (liste de base de données SQL et NoSQL).
* **Docker Compose Support** : permet de générer le fichier docker-compose.yaml avec les données de la base de données sélectionnée.
* **Flyway Migration** : outil permettant de gérer les migrations de la base de données.
* **Validation** : outil permettant la validation des données saisies par l'utilisateur en configurant les paramètres sur les entités.


## Quelques annotations utiles

