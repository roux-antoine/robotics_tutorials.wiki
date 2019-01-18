<!-- TITLE: Les servo-moteurs -->
<!-- SUBTITLE: Quelques généralités sur les servo-moteurs, et comment les utiliser -->

---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

---

# C’est quoi un servo ? 

## intro

Un **servo-moteur**, comme son nom l'indique, c'est un moteur qui est asservi ! (du latin *servus, i (m)* : l'esclave, rien à voir avec le cerveau ^^)
C'est gross-modo un MCC + un réducteur + un mini contrôleur, et ça ressemble à ça : 

![Servo](/uploads/tuto-moteurs/servo.png "Servo")

Dans 99% des cas, ça se commande en PWM, pour asservir : 
- soit la position
- soit la vitesse


## Rotation non continue

Ce sont les servos les plus classiques, qui ont une course de 180°. On les commande en angle, c'est à dire :
- qu'ils vont à la position angulaire qu'on leur donne
- qu'ils tentent d'y revenir si il y a une perturbation extérieure

C'est donc idéal pour tout ce qui est pince, machoire de pince, trappe...

Les grandeurs importantes sont : 
- **tension d’alimentation** : souvent 5V pour les petits, autour de 7V pour les gros
- **couple nominal** : donné en kg . cm, c'est à dire quelle masse le servo peut soutenir si elle est au bout d'un axe de 1 cm de long
- **matériau des engrenages** : ok c'est pas une grandeur ^^ Mais c'est quand même important, car dès que le couple devient un tout petit élevé, les engrenages en plastique peuvent casser, et le servo est alors inutilisable...

En ce qui concerne les servos de petite taille (souvent appelés MG-80), on peut être tenté d'en acheter de piètre qualité (donc pas chers), mais il faut savoir qu'ils ne sont pas puissants/solides du tout ! C'est bien pour les tests (et encore...), mais il vaut parfois mieux mettre 10€ par servo plutôt que d'en cramer plusieurs (et donc les démonter, les remplacer, recalibrer les suivants...)

Autre chose super importante : les servos ont un cable ! Il faut donc penser à laisser un trou pour le faire passer quand on conçoit un support en CAO. Je vous encourage vivement à aller voir le tuto sur les astuces diverses en méca pour en savoir plus.

## Rotation continue
La course de l'axe n'est alors pas bloquée : il peut faire autant de tours que l'on veut. En toute logique, ce qu'on asservi n'est donc pas la position, mais la vitesse de rotation.
On n'a pas trop l'habitude de les utiliser, du coup je n'en sais pas beaucoup plus.

## Le reste

Il existe un bon nombre d'autres servos un peu plus avancés, qui renvoient des informations de couple, de position... 
On n’a pas l’habitude de les utiliser, mais ça peut se révéler pratique pour vérifier si on a bien attrapé qqch par exemple. Ils ont alors un protocole de communication plus avancé que le PWM.

Quelques exemples : 
- Dynamixel : https://www.robotshop.com/en/dynamixel-smart-servo-motors.html
- HerxuleX : https://www.robotshop.com/en/hovis-herculex-parts.html

# Exemple de code

Arduino a tout prévu, il y a une bibliothèque **Servo.h** avec des fonctions pour les commander ! 

```c++
#include <Servo.h> //On inclue la bibliothèque

Servo myServo;  //On créé un objet Servo, sur lequel on pourra appliquer des fonctions   

void setup() 
{
  myServo.attach(9);  // On "attache" le servo au pin numéro 9 (il faut qu'il soit PWM !)
}

void loop() 
{
  myServo.write(0);              
  delay(1000);  
  myServo.write(180);              
  delay(1000); 
}
```

Rien de bien extraordinaire, mais on voit la puissance de cette simplicité :smile:. Rien de plus facile que de faire aller le servo à une position pour remonter une pince par exemple.

# Exemples d’exercices pour s’entrainer

- Faire aller un servo d’un côté à l’autre successivement, par incréments de 1°
- Faire varier l’angle d’un servo en fonction de la valeur renvoyée par un potentiomètre

# Liens utiles
https://www.arduino.cc/en/Reference/servo
https://fr.wikipedia.org/wiki/Servomoteur

