<!-- TITLE: Les moteurs pas-à-pas -->
<!-- SUBTITLE: Quelques généralités sur les moteurs pas-à-pas -->

---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

---



# C'est quoi un moteur pas-à-pas ?

Un **moteur pas-à-pas** (ou **Stepper** en anglais) est un moteur qui, comme son nom l'indique, est capable de faire des toutes petites rotations (les fameux *pas*), sans être limité dans l'amplitude de rotation. Ça ressemble à ça : 

![Stepper](/uploads/tuto-moteurs/stepper.png "Stepper")

Il existe un bon nombre de technologies différentes, mais l'idée générale est la suivante : 
- il y a un aimant sur l'axe de rotation
- des bobines sont positionnées autour de cet aimant
- on peut *activer* un champ magnétique, à l'aide de ces bobines

Ainsi, un pas-à-pas est capable de faire des rotations de l'ordre de 1 degré ! Et de plus, en comptant le nombre de pas qui ont été faits, on peut connaitre sa position à tout instant sans encodeur (en supposant que aucun pas n'est sauté, une hypothèse souvent valable).

# Controller un moteur pas-à-pas

Tous ces aspects pratiques, comparé notamment à un servo, viennent avec des compomis au niveau de la commande. En effet, ce n'est pas aussi simple qu'un bon vieux PWM.
Il faut utiliser un contrôleur (qui dépend du type de pas-à-pas choisi), et une bibliothèque spécifique. Encore une fois, Arduino nous vient en aide avec une bibliothèque qui comporte des fonctions pour avancer d'un pas, tourner à une certaine vitesse... : https://www.arduino.cc/en/Reference/Stepper
D'autres bibliothèques existent, pour Raspberry notamment...

Il ne faut pas avoir peur de cette difficulté supplémentaire, car Google regorge de tutos qui expliquent comment se servir de pas-à-pas :smile:. 

# Liens utiles

https://www.arduino.cc/en/Reference/Stepper
https://fr.wikipedia.org/wiki/Moteur_pas_à_pas
https://learn.adafruit.com/adafruits-raspberry-pi-lesson-10-stepper-motors/overview
