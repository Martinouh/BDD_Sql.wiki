# Qu'est-ce qu'une base de données : 

Une base de données (en anglais : database) est un outil permettant de stocker et de retrouver l'intégralité de données brutes ou d'informations en rapport avec un thème ou une activité ; celles-ci peuvent être de natures différentes et plus ou moins reliées entre elles. Dans la très grande majorité des cas, ces informations sont très structurées, et la base est localisée dans un même lieu et sur un même support. Ce dernier est généralement informatisé.


# Installation : 

### Première étape télécharger l'image : 

> docker pull mysql:latest

### Lancer le container : 

> docker run --name=mysqlserver \

> -e MYSQL_USER=martinouh -e MYSQL_PASSWORD=gorlier258/ \

> -e MYSQL_DATABASE=wt5db -e MYSQL_ROOT_PASSWORD=gorlier258/ \

> -p 3306:3306 -d \

> --volume=/home/"$USER"/wt5/wt5-mysql/etc:/etc/mysql/conf.d \

> --volume=/home/"$USER"/wt5/wt5-mysql/var/lib/mysql:/var/lib/mysql \

> --volume=/home/"$USER"/wt5/wt5-mysql/log:/var/log/mysql \

> mysql:latest

`Le port 3306 corresponds au port tcp mysql server`

**Se connecter au serv MYSQL**

> docker exec -ti mysqlserver bash

Une fois dans le container : 

> mysql -u martinouh -p

Montrer les databases : 

> show databases;

Sélectionner une databases : 

> use nomdeladb;

Montrer les tables : 

> show tables;

Créer une table : 

> CREATE TABLE Persons(

> PersonID int,

> LastName varchar(255),

> FirstName varchar(255),

> Address varchar(255),

> City varchar(255)

> );

Insérer des données dans notre table crée : 

> INSERT INTO Persons (PersonID, LastName, FirstName, Address, City)

> VALUES ('1', 'Gorlier', 'Martin', 'Chemin des roches', 'Dongelberg');



### Maintenance : 

Arrêter le container : 

> docker stop mysqlserver

Fonctione avec le --name du container

Supprimer le container arrêté : 

> docker rm mysqlserver

Accèder au container en mode console : 

> docker exec -it mysqlserver bash 
