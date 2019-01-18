<!-- TITLE: Guide impression 3D sur Ultimaker -->
<!-- SUBTITLE: Voici un guide avec quelques trucs à savoir à propos des imprimantes 3D (surtout Ultimaker), les différentes étapes du lancement de la pièce, et quelques conseils en cas de problème. -->

---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

---

# Le plastique

Les Ultimaker sont capables d'imprimer deux types de plastique : le PLA et l'ABS. Le premier est le plus facile à imprimer : il adhère bien au plateau, se rétracte peu... L'ABS est un peu plus solide et est imperméable (***à vérifier***), mais dans 99% des cas je trouve que le PLA est mieux. 
Le réglage du type de plastique se fait soit dans les paramètres de l'imprimante elle-même, soit dans Cura, soit un peu dans les deux (ça dépend du modèle de l'imprimante). 


# Étapes lancement impression

## Step 1 : récupérer le fichier .stl
-	La pièce doit déjà être « compatible » avec l’impression 3D : le moins possible de zones au-dessus du vide, pas de zones trop fines… Allez voir les autres guides CAO :smiley:
-	Dans votre logiciel de CAO préféré (OnShape, SolidWorks...), exporter la pièce en format .stl


## Step 2 : préparer le fichier .gcode

-	Télécharger au besoin le logiciel Cura (https://ultimaker.com/en/products/ultimaker-cura-software)
-	Importer le fichier .stl (bouton en haut à gauche), et positionner la pièce avec les boutons du panneau de gauche.
-	Il faut ensuite sélectionner les bons paramètres dans le panneau de droite :
    -	**Imprimante** : Ultimaker 2 ou 2+ en fonction, et type de plastique (ABS ou PLA) si il est demandé. Attention, si il n'est pas demandé il faut régler manuellement les paramètres de température.
    - **Profil** : "fine" est en général suffisant (c'est beaucoup plus rapide et il est quasi impossible de voir la différence avec "très fine")
    - Pour **qualité** et **coque**, laisser les valeurs par défaut
    - **Densité** : 15-20% pour des pièces mécaniquement non-contraintes, 30% pour des pièces contraintes (au-delà c’est overkill)
    - **Rétractation** : laisser "oui", ça évite que le fil continue à sortir quand la tête va à un point de la pièce à l'autre
    - **Vitesse** : À changer en fonction du type de plastique -> aller voir le tableau en lien à la fin.
    - **Refroidissement** : laisser "oui"
    - **Générer les supports** : "oui" s’il y a des grandes zones dans le vide, mais à éviter si les zones dans le vide sont juste des trous (par exemple pour une vis qui sera en position horizontale). On peut aussi régler les paramètres du support, pour qu'il soit plus ou moins solide par exemple (c'est dans un menu un peu caché, cf à la fin)
    - **Adhérence du plateau** : "Jupe" fait juste un petit contour en plastique qui ne touche pas la pièce, "Bordure" fait un petit contour qui touche la pièce, et "Radeau" fait un gros contour épais en dessous et autour de la pièce. Dans 99% des cas, un contour de 5mm est parfait, car il empêche la pièce de se décoller et s&#39;enlève facilement après.
    - **Séquence d’impression** : C’est pour quand on imprime plusieurs pièces en même temps. "Un à la fois" ou "Tout en même temps" sont assez indifférents. Il faut juste savoir que "Un à la fois" diminue la hauteur d'impression.

- Puis enregister avec le bouton en bas à droite


## Step 3 : mettre le fichier sur l’imprimante

-	Prendre la carte SD de l’imprimante et la mettre dans l’ordi
-	Choisir "Enregistrer sur lecteur amovible" dans Cura, en donnant un nom clair ^^
-	Mettre la carte SD dans l’imprimante, l’allumer avec le bouton derrière, passer un petit coup pour enlever la poussière du plateau
-	Choisir "Print", puis choisir la bonne pièce 
-	L’imprimante se met à chauffer. Une fois à la bonne température, le plateau monte et quelques centimètres de plastique sortent de la buse
-	(à l'X ils ont pour habitude de mettre un petit coup de colle en spray sur le plateau à ce moment là)
-	L’impression se lance, plus qu’à attendre :smile: 


# Résoudre les problèmes

Si c'est une imprimante à nous (RIP :sob:), on peut tenter de la réparer nous-même, mais si c'est celle de l'U2IS ou du Fablab de l'X, autant appeler quelqu'un de compétent...
Voilà néanmoins quelques problèmes les plus courants : 

## Le fil ne sort pas (problème dans le feeder)

Le feeder est la partie qui entraine le fil à l'arrière de l'imrpimante. Il arrive assez souvent que le fil soit endommagé à cet endroit là et qu'il ne monte plus dans le tube.

![](/uploads/capture-decran-2018-05-21-a-18-56-23.png)

Dans ce cas :
- Aller dans Advanced, Maintenance, Move material. 
- Faire avancer le fil en tournant la molette + en le poussant dans le feeder avec l’autre main. (pro tip : regarder les petites aspérités sur le fil dans le tube transparent pour voir s’il avance)


## Le fil ne sort pas (problème dans la tête chauffante)

Si manuellement le fil ne veut pas remonter même si il n'est pas endommagé dans le feeder, il peut y avoir un bouchon dans la tête (là où le fil est chauffé). 

Dans ce cas: 
-	Enlever l’anneau bleu autour du tube au-dessus de la buse
-	Tirer le fil vers le haut pour le libérer
-	S’il y a une boule de plastique au bout du fil, la couper avec une pince
-	Regarder avec le flash d’un portable s’il y a un bouchon dans la chambre de chauffe. Si c’est le cas, utiliser une petite aiguille pour déboucher, en passant par le bas de la buse
-	Remettre le fil dans la chambre, de manière bien verticale
-	Remettre l’anneau et recommencer à faire avancer le fil avec la molette.


Si le fil ne sort toujours pas ou alors mal, peut être que la tête est un peu morte, dans ce cas ça peut valoir le coup de la changer (tous les 2 ans ça parait raisonnable).

## La pièce ne colle pas au plateau

Ce problème arrive assez fréquemment avec l'ABS et de temps en temps avec le PLA. Plusieurs petites choses peuvent améliorer la situation : 
- Augmenter la température du plateau (se fait quelque part dans le menu "Advanced" de l'imprimante)
- Mettre de la colle (soit en spray faite exprès pour les imprimantes 3D, soit un peu de UHU en tube classique :blush:)

Il faut faire assez attention à ça parce que si la pièce se décolle en cours d'impression, elle risque de se balader avec la tête et éventuellement de brûler ! 


# Idées en vrac

De temps en temps il peut être bon de récalibrer le plateau, mais la procédure est tellement peu précise que ce n'est pas sûr que ça améliore les choses... Pour le faire, aller dans le menu "Build plate" de l'imprimante.

Pour faire apparaitre les paramètres supplémentaires dans Cura, cliquer sur le petit engrenage à ce niveau là : 


![](/uploads/capture-decran-2018-05-21-a-18-56-34.png)

# Liens utiles
- Paramètres de température etc : https://ultimaker.com/en/resources/22225-how-to-print-with-ultimaker-pla

- De nombreux guides sur l'impression 3D et le design CAO : https://www.3dhubs.com/knowledge-base

- Troubleshoooting : https://support.3dverkstan.se/article/23-a-visual-ultimaker-troubleshooting-guide et https://support.3dverkstan.se/article/10-the

