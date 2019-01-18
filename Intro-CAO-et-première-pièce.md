<!-- TITLE: Intro CAO et première pièce -->
<!-- SUBTITLE: Quelques généralités sur les logiciels et comment créer une pièce -->



---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

Disclaimer : ça risque d'être un beau bordel :satisfied:

---
# Introduction

## Les logiciels 

Tout d'abord, il faut choisir un logiciel :smile:. 
Un grand classique est **SolidWorks**. On est nombreux à y avoir un peu taté en prépa, et on trouve beaucoup d'aide et tutos, mais il a un certain nombre de désavantages : 
- ne tourne que sous Windows
- est payant (même si trouvable sur un certain site aux grands pieds...)
- pèse quelques bon gigas
- tout est en local

Du coup une bonne alternative est **OnShape**. Les avantages par rapport à SolidWorks sont : 
- dans le navigateur -> fonctionne avec tous les OS
- gratuit (dans ce cas tous les projets sont publics)
- rien à installer sur son ordi
- stocké sur leurs serveurs, donc on ne perd rien quand le local brûle :sob:, et on peut travailler à plusieurs en même temps
- avec un système de versionning genre Git
- Très très similaire à SolidWorks, du coup facile à prendre en main

Il y a une autre alternative un peu hybride, **Autodesk Fusion360** (dans le cloud, compatible Windows et Mac, gratuit pour les étudiants).

Dans la suite, les conseils s'appliqueront plutôt à SolidWorks et OnShape, qui sont construits dans le même esprit (en fait OnShape est un spin-off de SolidWorks).


## Idées générales de conception

### Générer une pièce 

Les deux grands modes de conception sont **surfacique** et **volumique** (les noms sont assez explicites ^^). Traditionnellement, à l'ENSTAR on ne fait que du volumique, du coup toute la suite du tuto concernera ce mode de conception.

Très grossièrement, le design d'une pièce est une succession de fonctions, et principalement :
- création d'esquisse
- extrusion (en positif ou négatif) / révolution...
- congés / chanfreins

Revenons sur les différentes *fonctions* qui existent (des exemples pratiques se trouvent dans la section suivante) : 
- **Esquisse**. C'est un dessin en 2D, réalisé sur un plan (soit un plan de base de l'environnement, soit une face existante de la pièce en cours). Elle peut servir de base à une extrusion, ou alors être un outil pour une symétrie, une révolution...
- **Extrusion**. C'est une fonction qui créé de la matière ou en enlève, à partir d'une esquisse fermée. C'est idéal pour générer un volume qui est identique selon une direction (cylindre, pavé...) ou pour enlever de la matière (un trou pour passer une vis...).
- **Révolution**. C'est une fonction qui créé un volume autour d'un axe de révolution (quelle surprise ^^) par exemple un cône.
- **Congé / chanfreins**. Ce sont les deux fonctions qui arrondissent ou tronquent des angles. En plus de faire des pièces plus jolies, ça peut faire gagner la pièce en solidité, puisque les contraintes mécaniques se concentrent là où il y a des angles et des changement de géométrie.



### Assembler des pièces

# Une première CAO dans OnShape

OnShape contient un grand nombre de fonctions (et SolidWorks encore plus !), du coup cette partie ne constitue qu'une mise-en-bouche de tout ce qui peut être fait. En allant chercher dans la doc officielle, vous trouverez beaucoup plus d'infos et de fonctions qui vous faciliterons la tâche.
Pour OnShape : https://learn.onshape.com
Pour SolidWorks : https://www.solidworks.com/sw/resources.htm

Nous allons maintenant faire deux pièces et un assemblage ! On va se lancer dans la conception d'un système bielle-piston (très simplifié ^^), c'est parti :smile:
(encore une fois, il y a beaucoup d'aide bien faite et de tutos vidéos qui expliquent les différentes fonctions, cet exemple est juste là pour donner les premières clés)

## Étape 1 : Part Studio

### La bielle

On commence par créer un nouveau document, et à aller dans le premier Part Studio. 
![0](/uploads/tuto-bielle-piston/0.png "0")
C'est un peu vide pour le moment ^^.  Les 3 parties les plus importantes de l'interface sont : arbre des fonctions (il se remplit au-fur-et-à-mesure de la création), création d'esquisse et génération de matière (ou enlèvement). Tout le reste du bandeau n'est pas capital dans un premier temps, mais est bien utile quand même.

On va donc créer une première esquisse -**Sketch** dans la langue de Shakespeare- (sur un plan quelconque) et à l'aide des formes géométriques possibles, dessiner une base pour notre bielle (pour le moment sans se préoccuper des dimensions) : 

![1](/uploads/tuto-bielle-piston/1.png "1")

On peut ensuite utiliser l'outil **Dimension** pour coter notre bielle : 

![2](/uploads/tuto-bielle-piston/2.png "2")

Ensuite, utiliser l'outil **Trim** (super utile pour assembler des formes simples) pour supprimer les deux arcs qui ne nous intéressent pas.
On est maintenant prêts à générer de la matière avec **Extrude** (le bouton avec deux cubes en haut à gauche). Parmi les nombreuses options, nous allons nous contenter de faire un extrude **Blind** de 10mm. 

![2 5](/uploads/tuto-bielle-piston/2-5.png "2 5")

On peut réitérer le même genre de procédure pour ajouter un peu de matière autour des deux axes : 

![3](/uploads/tuto-bielle-piston/3.png "3")

Et ensuite faire quelques congés à l'aide du bouton **Fillet**. Il suffit de cliquer sur une arête pour la congé-iser : 


![4](/uploads/tuto-bielle-piston/4.png "4")

On y est presque, on va maintenant faire la deuxième moitié de la bielle, par symétrie. C'est encore une fois un outil qui permet de gagner beaucoup de temps !
Pour cela cliquer sur le bouton **Mirror**, puis sélectionner la pièce à symétriser, et le plan de symétrie : 

![5](/uploads/tuto-bielle-piston/5.png "5")

Et voilà :smile:


### Le piston

Pour cette deuxième pièce, on va tirer partie de sa géométrie de révolution. Faire une première esquisse avec deux éléments : une coupe du cylindre (encore une fois avec des dimensions au pif pour commencer), et un axe de construction sur le côté. On cote ensuite tout ça :  

![6](/uploads/tuto-bielle-piston/6.png "6")

On peut valider l'esquisse, observer le résultat et lancer la fonction **Revolve** (en haut à gauche). On sélectionne l'esquisse à faire tourner et l'axe de rotation :

![7](/uploads/tuto-bielle-piston/7.png "7")

Et voilà ce que ça donne : 

![8](/uploads/tuto-bielle-piston/8.png "8")

Dernier petit détail, on va créer l'axe de rotation de la bielle, en créant une nouvelle esquisse sur le plan qui passe au centre du cylindre. C'est un peu plus sioux mais ça se fait bien ^^ :

![9](/uploads/tuto-bielle-piston/9.png "9")

Et pour générer la matière, on va utiliser la fonction **Extrude**, cette fois-çi dans les deux directions, et en changeant la condition d'arrêt. En effet, ça n'aurait pas trop de sens de faire l'extrusion sur N mimilètres, du coup autant lui dire d'aller jusqu'à la prochaine surface avec **Up to next** :

![9 5](/uploads/tuto-bielle-piston/9-5.png "9.5")

(oui la couleur a changé, je vous laisse aller jouer avec les paramètres en faisant un clic droit sur la pièce ^^).
C'en est fini pour les pièces, on peut maintenant passer à l'assemblage.


## Étape 2 : l'assemblage

On peut maintenant aller dans l'onglet assemblage en bas, et on arrive dans cet espace : 

![9 6](/uploads/tuto-bielle-piston/9-6.png "9.6")

Il suffit d'insérer les pièces à l'aide du bouton en haut à gauche : 

![10](/uploads/tuto-bielle-piston/10.png "10")

Et on va maintenant pouvoir les contraindres à l'aide de liaisons qui nous rapellent les plus grandes heures des cours de SI.
Par exemple, la liaison pivot (ou ici **Cylindrical**). Il faut sélectionner avec grand soin les surfaces que l'on veut contraindre (le petit axe de bielle et l'axe intérieur du piston). La sélection des surfaces est un peu piégeuse dans OnShape... Au pire on se rend vite compte que quelque chose s'est mal pensé après avoir validé, lorsque les pièces se retrouvent dans des configurations étonnates ^^.  

![11](/uploads/tuto-bielle-piston/11.png "11")


# Conclusion

Et voilà pour ce premier exemple. Alors bien sûr il manque des liaisons (par exemple pour arrêter la translation entre les deux pièces), mais c'est un bon début. Et comme pour beaucoup de choses, il n'y a qu'un moyen de progresser : pratiquer :smile:. Alors du coup vous pouvez tenter de continuer à modéliser un moteur, une figurine quelconque, ou tout ce que vous voulez pour tater un peu et découvrir toutes les possibilités de OnShape ! 




# Liens utiles
Les docs officielles : 
- Pour OnShape : https://learn.onshape.com
- Pour SolidWorks : https://www.solidworks.com/sw/resources.htm

Le site de Romain Ginestou : https://solidworks-insight.com

De nombreux guides sur l'impression 3D et le design CAO : https://www.3dhubs.com/knowledge-base