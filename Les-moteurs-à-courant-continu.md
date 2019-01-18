<!-- TITLE: Les moteurs à courant continu -->
<!-- SUBTITLE: Quelques généralités sur les MMC, et comment les utiliser -->

---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

---

# C’est quoi un MCC ? 

Je ne vais pas revenir sur les cours de physique / SI de prépa, mais en très gros c’est deux cables qui acceptent du courant continu, et un axe moteur qui se met à tourner quand on branche le tout ^^

Ce qu'il est utile de savoir, c'est que la vitesse de rotation est proportionnelle à la tension appliquée, et que le courant est proportionnel au couple.
Un MCC sont souvent associé à un **réducteur**, pour abaisser la vitesse de réduction (qui est autour de quelques milliers de tours/min en ordre de grandeur) et augmenter le couple.


//mettre photo ?

## Grandeurs importantes : 

Quand on regarde la doc d'un moteur, on retrouve en général les informations suivantes : 
- **tension nominale** : c'est la tension de fonctionnement pour laquelle le moteur a été construit (on peut l'alimenter en dessous, mais éviter de l'alimenter au dessus sinon il y a risque de surchauffe) (***À valider***)
- **vitesse de rotation nominale** : c'est la vitesse à laquelle l'arbre moteur tourne quand il est alimenté à la tension nominale, sans charge. (***À valider aussi***)


## Cas d’utilisation : 

Les MCC ne sont pas limité en angle (contrairement aux servo-moteurs), peuvent avoir à peu près toutes les vitesses de rotation (garce aux réducteurs), et un bon couple, ils sont donc particulièrement adaptés pour **la propulsion** (cf le tuto sur les différents modes de propulsion pour plus d'infos).

On peut aussi s'en servir pour faire tourner des petits objets, comme par exemple des cylindres lors de la Coupe 2017.

# Comment ça se pilote ? 

L’idée pour faire varier la vitesse de rotation et de faire varier la tension, à l’aide d’une **carte moteur** (en gros un **hacheur** pour ceux qui ont vu ça en prépa). 
Un exemple de carte moteur de qualité (la **Cytron MD10C R3**), utilisé par un bon nombre d'équipes à la Coupe : 
![Cytron](/uploads/tuto-moteurs/cytron.png "Cytron")

Voici un schéma de principe pour mieux comprendre : 
![Schema Cytron 2](/uploads/tuto-moteurs/schema-cytron-2.png "Schema Cytron 2")

- On alimente la carte avec la tension de puissance (par exemple 12V)
- On sélectionne le sens de rotation avec le pin DIR (0V -> dans un sens, 5V -> dans l'autre)
- On sélectionne la vitesse avec le PWM (ça dépend des cas, mais par exemple : 0 -> arrêt, 255 -> à fond)
- La tension hachée sort par les bornes A et B (il est normal que ces fils ne soient pas appelés *alim* et *masse* car le MCC est un composant **symétrique**).

Ce qui est pratique avec cette carte moteur en particulier est qu'elle a deux boutons de test, pour faire tourner les moteurs même quand aucun PWM n'est branché.
# Liens utiles
https://openclassrooms.com/courses/programmez-vos-premiers-montages-avec-arduino/le-moteur-a-courant-continu-partie-1-transistors-et-sorties-pwm