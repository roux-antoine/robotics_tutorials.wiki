<!-- TITLE: Les capteurs infrarouges (distance)-->
<!-- SUBTITLE: Quelques généralités sur les capteurs infrarouges de distance, et comment les utiliser -->

---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

---

# C’est quoi un capteur infrarouges ?
## Introduction

Un **capteur infrarouges** (ou IR en abrévié) est **un capteur de distance** qui fonctionne avec des infrarouges (whaou ^^). Ça ressemble à ça : 

![Ir](/uploads/tuto-capteurs/ir.png "Ir")
(C'est le GP2Y0A21YK0F de chez Sharp, une marque classique :smile:)

On remarque : 
- un émetteur
- un recepteur 
- 3 pins :
	- alim 5V
	- masse
	- output

(Il en existe aussi avec 4 pin)

## Fonctionnement

Le fonctionnement ne pourrait être plus simple :smile: : 
- on alimente avec du 5V logique et la masse
- une tension analogique entre 0 et 5V sur le pin output donne une information sur la distance entre le capteur et un obstacle


Il faut juste faire une phase de calibration, car la relation entre la tension et la distance n'est pas linéaire. La relation entre les deux ressemble en général à ça : 

![Irsensor 1](/uploads/tuto-capteurs/irsensor-1.png "Irsensor 1")

## Avantages et inconvénients

Tout d'abord, il y a une grande gamme de capteurs IR (en terme de prix, qualité...), je vais donc me concentrer sur ceux qu'on trouve autour de 10->15€

Les avantages sont les suivants : 
- pas cher
- portée correcte : 5 cm -> 35 cm environ
- un peu directifs (10° à la louche)

Et en ce qui concerne les inconvénients : 
- précision de l'ordre de qques centimètres
- peut être perturbé (par un autofocus d'appareil photo par exemple)
- la calibration dépend du matériau de l'obstacle (en particulier de sa transparence)

# Comment ça s'utilise ?
Un exemple de code tout simple : 


```c++
int inPin = A0;
int sensorValue = 0;

void setup() 
{
  Serial.begin(9600);
}

void loop() 
{
  sensorValue = analogRead(inPin);
  Serial.println(sensorValue);
  delay(300);
}
```

C'est un exemple idéal pour utiliser le *serial plotter* et visualiser graphiquement la distance. 
# Exemples d'exercices pour s'entrainer

Un bon exemple d'entrainement est de coder un petit "évitement" : avoir un capteur IR, qui déclenche un action lorsqu'un obstacle est plus proche que 10 cm. L'action peut être quelque chose du genre allumer une LED, arrêter la rotation d'un servo...
Et puis une fois que ça fonctionne, essayer de faire en sorte que l'action reprenne une fois que l'obstacle s'est éloigné :smile: 

# Liens utiles
N'hésitez pas à remplir cette section :satisfied:
