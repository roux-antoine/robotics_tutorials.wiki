<!-- TITLE: Fabriquer ses cartes élec -->
<!-- SUBTITLE: Quelques conseils sur les logiciels, méthodes de fabrication et bouts de circuit utiles -->

--- 

Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Intermédiaire

---

# À quoi ça sert

Mais pourquoi s’embêter à faire des cartes, on s’en sort très bien avec des breadboards…? En fait non ^^ Dès que le projet devient un peu gros (par exemple les robots de la Coupe), les plaques sans soudures rencontrent leurs limites : 
- on ne s’y retrouve pas
- c’est un festival de courts-circuits et de faux contacts
- les jumpers ne sont pas faits pour les gros courants

Du coup, mieux vaut se tourner vers la fabrication de cartes qui répondent à nos besoins ! Et même si en 2018 on a essayé d’en fabriquer des aussi génériques et réutilisables que possible, elles ne sont pas parfaites et ont quelques problèmes (cf leur article dédié).

# Les logiciels

## Fritzing

Le plus facile à prendre en main, **Fritzing** permet de faire des montages en mode « visuel », des schémas électriques et des circuits imprimés.

Avantages : 
- prise en main en quelques minutes
- gratuit
- les composants classiques et Arduino sont déjà dans la toolbox

Inconvénients : 
- il n’est plus maintenu
- les formats d’exports sont très limités : 
	- PDF : pratique pour la gravure chimique mais c’est tout
	- gerber étendu : on a jamais réussi à l’exporter dans le logiciels qui en principe peuvent lire ce genre de fichier
	- format fritzing : aucun fabricant ne l’accepte, sauf un : Aisler.

En conclusion, si vous êtes sûr que Aisler l’accepte encore, c’est une des meilleures options.

## Eagle

**Eagle** est la référence dans le milieu, mais n’est pas facile à prendre en main. De plus, certains composants Arduino doivent être ajoutés manuellement à la bibliothèque.

Avantages : 
- tous les fabricants acceptent ses formats d’export
- une bonne aide en ligne
- gratuit pour les étudiants

Inconvénients : 
- difficile à prendre en main
- pas vraiment fait pour tout ce qui est Arduino

En conclusion, c’est une valeur sûre mais il faut avoir du temps à y consacrer.

## le truc autre dont j'ai oublié le nom



# Les méthodes de fabrication 
## Méthode chimique

La **méthode chimique** utilise des produits corrosifs et des lampes UV pour enlever le cuivre d’une plaque. 
Les étapes sont (en gros) :
- on place un pochoir qui a la forme du circuit sur la plaque de cuivre vierge
- on illumine avec une insoleuse (une sorte de cabine de bronzage ^^)
- on laisse tremper dans une solution corrosive
- fini

Avantages : 
- on peut le faire soi-même

Inconvénients : 
- besoin de matériel (insoleuse + produits corrosifs)
- dangereux
- il faut vraiment avoir le coup de main
- même avec le coup de main les pistes ne sont pas parfaites…

En conclusion, ce n’est vraiment pas ce qu’il y a de plus simple. Ils l’ont fait en 2016, mais on dû s’y reprendre à deux fois (même avec l’aide de Samuel, qui s’y connaissait) et les cartes n’étaient pas top (pistes trop fines…).


## Gravure anglaise

La **gravure anglaise** est un peu le même esprit que la méthode chimique, sauf que le cuivre n’est pas enlevé par des produits corrosifs mais par une fraiseuse. 

Avantages : 
- on peut le faire soi-même (si on a accès à une fraiseuse ^^)
- les cartes sont plus propres que la méthode chimique

Inconvénients : 
- trouver un format de fichier commun au logiciel de CAO électronique et à la fraiseuse peut être très compliqué

En conclusion, c’est une méthode qui est sûrement géniale si on a accès à une bonne fraiseuse. On a essayé en 2018 avec le CharlyRobot de l’U2IS, mais il est tellement vieux qu’on n’a pas réussi à lui faire accepter le dessin vectoriel de la carte.

## Les faire fabriquer

C’est un peu la solution du faible, mais au moins ça fonctionne ^^

Avantages : 
- cartes de qualité

Inconvénients : 
- possiblement cher (parfois les fabricants ne permettent pas de fabriquer les cartes à l’unité mais par paquet de 2 ou 3)
- il faut s’assurer que le format d’export est accepté par des fabricants

En conclusion, c’est sûrement la meilleure option. En 2018 on a payé 100€ environ pour 3 cartes, mais au moins elles étaient parfaites, avec du film de protection au dessus des pistes. Mieux vaux y mettre le prix plutôt qu’arriver à la Coupe avec des cartes bancales bourrées de courts-circuits. 


# Bouts de montage utiles

## Bouton poussoir

Bon tuto : https://eskimon.fr/tuto-arduino-204-un-simple-bouton

## Interrupteur

Cf les cartes des années précédentes ;)

## LED

Bon tuto : https://eskimon.fr/tuto-arduino-201-notre-premier-programme



# Conseils en vrac
Quelques conseils en vrac : 
- attention à la largeur des pistes quand on veut y faire passer de la puissance
- on peut utiliser des jumpers quand deux pistes se croisent
- attention à l’espacement entre les pins (dans le logiciel on perd vite les échelles, et le soudage peut devenir compliqué)
- attention à ne pas dessiner la carte à l’envers (il faut savoir jongler entre les vues de dessus et dessous)
- attention à l’ordre des pins, pour les servos et capteurs notamment (c'est souvent une combinaison de ALIM - GND - DATA, mais l'ordre peut varier)



# Liens utiles 
https://club-intech.minet.net/index.php/Gravure_chimique
https://eskimon.fr
