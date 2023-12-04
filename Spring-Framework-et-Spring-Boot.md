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
A remplir au fur et à mesure

# Flyway Et JPA Buddy

## Flyway
Il s'agit d'une librairie compatible avec Spring permettant de gérer les fichiers de migrations.
A l'initialisation du projet, un dossier ressources/db.migrations a été créé.
Dans ce dossier, créer votre premier fichier de migration (script SQL) qui respecte ces conventions : 
V(version)[numéro]__[action].sql
Exemple : V1__create_users.sql.

Ces différents scripts seront stockés dans la table flyway_schema_migration, automatiquement créée lors du premier lancement de l'application.

Pour plus d'informations, aller voir la documentation officielle https://documentation.red-gate.com/flyway/quickstart-how-flyway-works

## JPA Buddy
Il s'agit d'un plugin de IntelliJ qui facilite la création des fichier de migration. Il peut prendre en compte les différentes entités créer dans l'application et génère le script SQL correspond. Prend en charge aussi les différentes relations.
![image](https://github.com/MelvinCou/cash-manager/assets/148697711/7678be1b-f71f-4544-97f9-48e35e0d876e)

Sélectionner Flyway Versionned Migration.

![image](https://github.com/MelvinCou/cash-manager/assets/148697711/e519172c-b6c9-4544-9002-db9cc672524d)

Rajouter votre DB connection si cela n'est pas rempli automatiquement, puis OK.
![image](https://github.com/MelvinCou/cash-manager/assets/148697711/6eb71cce-19c9-408e-a7b5-a53c4af47047)

Entrer le nom du fichier (voir ci-dessus pour convention de nommage), puis valider.
![image](https://github.com/MelvinCou/cash-manager/assets/148697711/8a6d4d04-4213-4c7b-b495-85290cf75773)

Votre nouveau fichier de migration est créé !

Pour plus d'informations, aller voir la documentation officiel https://jpa-buddy.com/documentation/