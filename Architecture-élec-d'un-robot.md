<!-- TITLE: Architecture élec d'un robot -->
<!-- SUBTITLE: Quelques conseils pour l'architecture électrique des robots -->

--- 

Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

---
**Disclaimer** : je m'y connait pas trop en élec, du coup ces quelques conseils sont un bon point de départ mais une petite vérification n'est jamais superflue ^^

# Logique VS puissance
La première grande notion quand on fait de l'élec est la différence entre le **circuit de puissance** et le **circuit logique**. La partie puissance concerne tout ce qui est moteurs, électro-aimants... en gros tout ce qui implique un gros courant (*ie* plusieurs centaines de milliampères). La partie logique est celle qui comporte les capteurs (généralement peu gourmants) etc.

Même si les deux se retrouvent bien souvent sur une même carte, il faut faire attention à ne pas les mélanger, au risque de griller capteurs, Arduino et autre Raspberry (les courants admissibles maximum sont trouvable sur les datasheets). 

La différence se traduit aussi dans les composants à utiliser : 
- jumpers, fils de petit diamètre : logique seulement (sinon ça crame, au sens propre du terme)
- breadboards : ça dépend, mais autant éviter les gros courants
- fils de gros diamètre : ce n'est pas dangereux de les utiliser pour l'alimentation logique, mais peut être que ça n'est pas bon pour le signal ***(à vérifier)***
- sur les circuits imprimés : penser à mettre des pistes larges pour la puissance
# Une architecture de base

## Quelques composants...

Très grossièrement, voici de quoi fabriquer une architecture électrique de base pour un robot du genre de ceux de la Coupe : 
- des batteries
- des convertisseurs
- un circuit imprimé avec tout branché dessus

### Les batteries

Il y en a différents types de **batteries**, avec leurs caractéristiques propres en terme de robustesse, puissance, dangerosité... Pous plus d'infos, aller voir le tuto spécifique sur les types de batteries :) 
C'est un point sur lequel passer un peu de temps est bénéfique, car sans puissance le robot se traine (et aussi car tout brancher au-petit-bonheur-la-chance peut entrainer des explosions...)

### Les convertisseurs

Les **convertisseurs** sont les composants chargés de convertir (sans blague) la tension de la batterie en fonction des composants alimentés derrière. En général, les batteries délivent du 12V, mais :
- les capteurs demandent le plus souvent du 5V
- l'Arduino entre 9V et 12V
- les moteurs ratissent toute la gamme de 5V à 12V (parfois même jusqu'à 24V)

Il arrive donc d'avoir plusieurs convertisseurs différents sur le même robot ! Dans tous les cas, ce sont des **convertisseurs continu -> continu** (les batteries ne délivent pas de l'alternatif ^^).

Petits conseils en vrac : 
- ce sont souvent eux qui grillent en premier si il y a un court circuit, il n'est pas ridicule de les considérer presque comme du consommable
- certains ont un petit potentiomètre pour régler la tension de sortie, idéal pour n'avoir qu'un seul modèle sur le robot
- certians ont un interrupteur : ça permet de ne pas avoir à les débrancher en permanence
- beaucoup possèdent des condensateurs (donc des composants qui ont une sens), et les brancher à l'envers peut entrainer l'explosion du convertisseur (j'en rigole maintenant mais j'ai failli perdre un oeil...) 

### Les circuits élec

Cf les autres tutos :) 

## ...et comment les agencer

Quelque chose qui ressemble à ça : 

![Archi Elec](/uploads/tutos-elec-vrac/archi-elec.png "Archi Elec")

**ATTENTION** : ici les deux batteries sont reliées, on ne peut pas le faire avec toutes (par ex les LiPo) !

# Ne pas avoir peur des calculs
On peut se demander comment choisir un modèle de convertisseur, de batterie... Une bonne pratique est de regarder leurs caractéristiques techniques pour voir si ça correspond à ce dont on a besoin. **Et pour ça, faisons quelques calculs !** (rien de bien méchant)

## Exemple 1 : les batteries

Si j'ai trouvé une batterie de 600 mAh, c'est donc qu'elle peut délivrer 600 milliampères pendant une heure. Si mon robot a deux moteurs de propulsion qui tirent chacun 1 ampère, je pourrais donc utiliser la batterie pendant au maximum 18 min... Il peut donc être judicieux d'aller voir ailleurs ^^

## Exemple 2 : les convertisseurs

Si j'ai trouvé un convertisseur 25W, c'est donc qu'il ne peut délivrer une puissance supérieure. Associé à une batterie 12V, il sera donc limité à 2,08 ampère en sortie. ***(sûr à 90% mais pas à 100%)***


# Liens utiles : 
- Des bons convertisseurs : https://www.robotshop.com/eu/fr/convertisseur-voltage-dc-dc-25w.html
