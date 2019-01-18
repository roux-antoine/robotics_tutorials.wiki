<!-- TITLE: Les vis -->
<!-- SUBTITLE: Quelques généralités sur les vis -->


---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

---

Whooa, un tuto sur les vis ! J'ai bien fait de venir à l'ENSTAR ^^ Dites vous que ça aurait pu être pire, vous auriez pu faire une prépa PT ! (meilleure fillière :satisfied:)
L'idée de ce guide est juste de donner quelques infos utiles sur ces petits bouts de métal qui font tenir nos robots debout.

# Différents types de vis
On ne vas ici s'intéresser qu'aux vis à métaux (en laissant donc de côté les vis à bois), car le bois n'est pas un matériau de choix quand on fait de la robotique (ou alors 8 jours avant la Coupe quand on est en panique ^^)

## Le filetage

Ça va aller vite, dans 99% des cas on utilise des vis dites **M**, c'est à dire à filetage métrique. En gros, cela signifie juste que l'angle des filets est normalisé à 60° et que les dimensions sont en mm etc, et non pas en pouces.

## Le diamètre

Rien de plus simple, une vis à filetage métrique de diamètre 3 mm est appelée **M3** etc. Dans 99% des cas, un diamètre de 3 mm suffit à encaisser les contraintes mécaniques, c'est donc un choix assez *safe* quand on conçoit. Les servos de petite taille se fixent en général avec des vis **M2**, et il arrive que les axes des servos soient de taille 2,5 mm.

Une fois qu'on connait le diamètre, on peut se référer à cette page pour avoir la profondeur à laquelle s'enfonce la vis à chaque tour : https://fr.wikipedia.org/wiki/Filetage_métrique. (pas utile au quotidien mais bon ^^)

Avoir le plus de vis possible de la même taille dans un robot permet de ne pas courir après toutes les tailles possible et imaginables quand on le monte, c'est un gain de temps à considérer !

## La tête et l'entrainement

Le plus souvent les têtes sont **cylindriques**, mais lorsqu'on veut que la tête de vis se noie dans la matière, passer à une tête **conique** peut être pratique. 
Les **vis de pression** (celles dont on se sert pour arrêter en rotation un arbre moteur) n'ont quand à elle pas de tête, c'est juste un trou hexagonal. 

L'autre paramètre important est l'**entrainement** (en gros, le type de tournevis associé). Voilà les trois plus classiques, classés par ordre de couple applicable croissant : 
- **fendu** (donc pour tournvis plat) : le plus pratique, car la taille du tournevis est alors assez indifférente.
- **cruxiforme** 
- **Allen** (aka un trou hexagonal) : c'est celui que l'on rencontre dans les vis de pression par ex.

# Quelques contextes d'utilisation

On évite en général de visser dans la matière (sauf pour le métal), car après quelques cycles de vissage/dévissage, le taraudage s'endommage (quelle allitération ^^), surtout dans toutes les matières plastiques un peu tendres.

Du coup, le plus simple pour fixer deux pièces et de faire un trou dans chaque, de faire passer une vis et de mettre un **écrou** de l'autre côté.

Pour faire un taraudage dans une pièce qui n'en a pas (un morceau de métal, un profilé alu), on peut utiliser un **taraud** :

![Taraud](/uploads/tutos-meca/taraud.jpg "Taraud")

- on commence par percer un trou plus petit que la vis (au moins 1 mm plus petit)
- puis on visse le taraud, pour fileter le trou

On peut aussi faire l'opération inverse, c'est à dire fileter un axe lisse, avec une **filière** : 

![Filiere](/uploads/tutos-meca/filiere.jpg "Filiere")

# Liens utiles

https://fr.wikipedia.org/wiki/Vis_de_fixation#Classification_par_forme_de_tête



