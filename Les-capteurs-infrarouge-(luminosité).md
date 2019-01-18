<!-- TITLE: Les capteurs infrarouges (luminosité) -->
<!-- SUBTITLE: Quelques généralités sur les capteurs infrarouges de luminosité, et comment les utiliser -->

---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

---

# Introduction

Ce genre de capteur est du même genre que ceux pour la distance, mais ils ne sont capables que de détecter des **variations de luminosité**.
Il y a un grand nombre de modèles différents, en voici un exemple (le QTR-1RC, qui ressemble à peu près à ceux du local) :

![Ir Luminosite](/uploads/tuto-capteurs/ir-luminosite.png "Ir Luminosite")

On remarque : 
- un émetteur (un des rectangles noirs)
- un récepteur (l'autre rectangle noir)
- 3 pins :
	- alim 5V
	- masse
	- output


# Principe
Il y a deux technologies majeures :
- **digital** : en deça d'un certian seuil, la tension renvoyée est de 0V, au delà c'est 5V
- **analogique** : la tension renvoyée est entre 0 et 5V en fonction de la luminosité. Attention, c'est très peu probable que la relation soit linéaire !

Certains reposent aussi sur une histoire de temps de décroissance de la tension, à vérifier...

Sinon c'est assez simple, on branche l'output à l'Arduino sur un pin digital ou analogique et on lit la tension avec la fonction correspondante :smile:

# Utilisation

Ça peut servir pour détecter des variations de luminosité fortes, notamment pour un** robot suiveur de ligne** : une ligne blanche entourée de deux lignes noires + deux capteurs de ce genre; et c'est parti !
On s'en est aussi servi en 2018 pour détecter la position du barillet : ce dernier était noir, et on avait disposé 4 bandes de scotch blanc aux angles auxquels on voulait s'arrêter.

Dernier détail, comme on compare en général la valeur retournée par le capteur à un seuil, il faut s'assurer que ce seuil n'est pas perturbé par la luminosté extérieure. Deux idées parmi le grand nombre de solutions possibles : 
- avoir une LED dédiée qui illumine la zone en pemanence
- modifier le seuil dynamiquement en fonction des valeurs à l'initialisation




