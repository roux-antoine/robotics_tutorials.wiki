<!-- TITLE: Ros -->
<!-- SUBTITLE: A quick summary of Ros -->

---
Auteur(s): YdG

---

## Pré-requis

Pour pouvoir utiliser ROS, il faut avoir un **système d'exploitation UNIX** (pour les **windows**, par des **install party** DaTa, des **dualbots**, **machines virtuelles** du style VirtualBox) une machine et **avoir installé ROS**.

***ATTENTION:***
Installer **ROS sur un PC windows** est une opération qui peut demander beaucoup de **temps et de patience**. Il faut donc être prêt à y consacrer un peu de temps et d'énergie pour que ça fait une bonne fois pour toute.

## La base

ROS c'est **un ensemble de codes qui lorsque lancés permettent de piloter un robot de façon structurée**.

Il va décomposer les fonctionnalités d'un robot en plusieurs **noeuds**, qui sont souvent des codes qui tournent en boucle, et qui vont communiquer entre communiquant entre eux des **messages** à travers des **topics**.

Un **exemple d'utilisation de ROS**: on a ci-dessous un schéma décrivant le fonctionnement d'une structure de code utilisant ROS pour piloter un robot TurtleBot qui suit une balle de ping-pong en utilisant du traîtement d'image.
![](https://markdown.data-ensta.fr/uploads/upload_7cfc69d018713efc6db9f4dc34121d69.PNG)


## Packages ROS

### C'est quoi un package ROS?

De la même façon que l'on peut partager des codes sur Python à travers des librairies, on peut le faire avec ROS à travers des package.

Les **packages open source** que nous avons déjà utilisés à l'ENSTAR sont par exemple:
- [**rosserial**](https://wiki.ros.org/rosserial "Link to rosserial web page"): permet notamment de **commander une Arduino**
- [**navigation**](https://wiki.ros.org/navigation "Link to navigation web page"): gère la **navigation d'un robot roulant** qui se repère avec des capteurs de type lidar, encodeur, sharp.

### Comment s'organise un package ROS?

Dans un package ROS, on retrouve déjà
- plusieurs **fichiers** dont:
-- le **README.MD**
-- le fichier **CMakelists.txt**: contient des **informations nécessaires à la compilation**
-- le fichier **package.xml**: contient aussi des **informations nécessaires à la compilation** mais plus particulièrement **répertorie les relations** de dépendance du package **avec d'autres packages**.

- plusieurs **dossiers** dont:
-- **src**: va contenir les **codes source de chaque noeud** (en Python ou en C++). En lançant ce code dans le terminal (après avoir lancé le core), on démare le noeud associé.
-- **include/*package_name***: contient les **codes python personnels importés** dans les fichiers sources
-- **launch** (parfois): contient les **launch files .launch**, permettant de lancer plusieurs noeuds à la fois. Parfois, on n'a qu'une seule launch file donc on n'a pas besoin de la créer.
-- **params** (parfois): contient des fichiers où sont stockées de manière organisée des paramètres qui sont utilisés dans les codes dans src ou include. Parfois, on n'a qu'un seul fichier de paramètre file donc on n'a pas besoin de la créer.
-- **msg** (parfois): contient des **fichiers de type .msg** avec des messgaes customisés.

## Liens intéressants

- Lien donnant sur des tutoriels pour savoir faire des manips de base: http://wiki.ros.org/ROS/Tutorials

- Un ouvrage donnant de bonnes bases pour codes en ROS, A Gentle Introduction to ROS: https://cse.sc.edu/~jokane/agitr/agitr-letter.pdf

- Le code du gros robot de 2018: https://gitlab.ensta.fr/enstar/Gros_robot_2018
