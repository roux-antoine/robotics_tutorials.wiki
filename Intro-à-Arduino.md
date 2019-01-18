<!-- TITLE: Intro à Arduino -->
<!-- SUBTITLE: Présentation d'Arduino et quelques conseils de debug -->

---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

---
# Introduction
## C'est quoi un micro-contrôleur ?

Une Arduino est un petit micro-contrôleur, c'est à dire une carte avec des entrée / sorties (aussi appelées input/output, ou I/O, ou GPIO) et un processeur sur lequel on met un programme.
L'idée est de commander des moteurs de toutes sortes, d'allumer des LED... en fonction par exemple de valeurs de capteurs, d'actions de l'utilisateur... Pour cela, on connecte tous les actionneurs/capteurs aux différents ports, et on upload un (unique) programme, qui tourne en continu dès que la carte est allumée.

Voici à quoi ressemble la Uno (modèle le plus classique) : 

![Arduino](/uploads/tuto-arduino/arduino.png "Arduino")

Parmi les pins certains ont plusieurs fonctions (communication...), du coup le mieux est de se référer à la doc pour être sûr de ne pas se planter :satisfied: : https://store.arduino.cc/arduino-uno-rev3

## Les différents types de pins

Les 3 grands types de pins sont : 
- **numériques** (digital en anglais) : ils peuvent envoyer 0 ou 5V, et lire une tension entrante de 0 ou 5V. Certains d'entre eux sont des pins PWM (pour Pulse Width Modulation), c'est à dire qu'ils peuvent "tricher" et envoyer une tension entre 0 et 5V (voir le 2e tuto Arduino pour plus d'infos).
- **analogiques** : ils peuvent lire une tension entrante entre 0 et 5V. C'est idéal pour connaitre la valeur renvoyée par un capteur par exemple.
- les autres ^^. Alimentation, communication... le mieux est d'aller voir la doc.

## L'IDE et la structure d'un programme

Pour écrire et uploader les programmes sur la carte, le plus simple est de passer par l'IDE Arduino (*Integrated Development Environment*), trouvable ici : https://www.arduino.cc/en/Main/Software. 
C'est un éditeur où on peut écrire le code (en language C) ou alors utiliser des exemples pré-existants. la fenêtre ressemble à : 

![Ide](/uploads/tuto-arduino/ide.png "Ide")

En ce qui concerne la structure du code : 
- Les déclarations de variables et fonctions se font au début du code, avant le **Setup**.
- La fonction **Setup** est lancée lorsque l'Arduino démarre, et on y fait généralement l'initialisation des pins, de la communication série...
- La fonction **Loop** est celle où la plupart du code est écrit. Les instructions sont excutées jusqu'à la fin du Loop, puis ça recommence, jusqu'à ce que l'Arduino s'éteigne ^^

On peut bien sûr découper le code en fonctions qui sont appelées dans le Loop, sinon le code serait un joli bordel ! 

Pour plus d'infos sur le language C : https://openclassrooms.com/courses/apprenez-a-programmer-en-c

## Téléverser le code et alimenter la carte

Une fois qu'on a écrit notre programme, il faut l'uploader (ou "téléverser" en bon français). Pour cela : 
- Sélectionner le type de carte. Ça se fait dans l'onglet **Outils** (dans la barre d'outils en haut), pus **Type de carte**. En général à l'ENSTAR on utilise des Uno (modèle de base) ou des Mega 2560 (la même que la Uno, avec plus d'I/O).
- Sélectionner le port. Toujours dans Outils, puis dans **Port**, cliquer sur le port sur lequel la carte est connectée. 
- Téléverser en cliquant sur le bouton avec une flèche vers la droite. Le code va alors être compilé et envoyé vers la carte (si tout se passe bien ^^). En cas de problème, se référer à la partie consacrée au debug un pue plus loin.


Une fois que le programme est dessus, il est exécuté dès que l'Arduino boot. 
Pour alimenter la carte, le plus simple dans un premier temps est de la connecter en USB à l'ordi. Il y a d'autres méthodes, mais elles feront probablement l'objet d'un autre tuto plus tard :satisfied:

# Les fonctions indispensables

Pour interagir avec l'extérieur, on utilise un certain nombre de fonctions qui lisent des valeurs, envoient une tension... Voici les principales :

## pinMode()

Elle s'utilise dans le Setup, pour déclarer si un pin sera en input ou output. 
La syntaxe est la suivante : 
- Pour déclarer le pin 13 comme input : `pinMode(13, INPUT)`
- Et en output : `pinMode(13, OUTPUT)`

Rien de bien compliqué ^^
Le mieux est de donner un nom au pin en fonction de ce qu'il fait, par exemple : 

```c++
int ledPin = 13;

void setup() 
{
  pinMode(ledPin, OUTPUT);
}

void loop() 
{
  // do something
}
```

Lien vers la doc : https://www.arduino.cc/reference/en/language/functions/digital-io/pinmode/

## digitalRead()

Encore une fois, rien de savant : cette fonction sert à lire la tension sur un pin digital.
Elle renvoit **LOW** (soit 0) si la tension est de 0V et **HIGH** (soit 1) si la tension est de 5V. Attention, comme c'est un pin digital, essayer de lire une tension entre les deux peut créer des comportments erratiques...

La syntaxe est la suivante : 

```c++
int inputPin = 13;
int readValue = 0;

void setup() 
{
  pinMode(inputPin, INPUT);
}

void loop() 
{
  readValue = digitalRead(inputPin);
	// do something
}
```

Exemple d'utilisation : lire la valeur de la tension au niveau d'un interrupteur pour savoir s'il est ouvert ou fermé.
Lien vers la doc : https://www.arduino.cc/reference/en/language/functions/digital-io/digitalread/

## digitalWrite()

Ça commence à devenir limpide maintenant, cette fonctio sert à envoyer une tension sur un pin digital. Il y a donc deux possibilités : 0V (**LOW**) ou 5V (**HIGH**).
La syntaxe est la suivante : 

```c++
int outputPin = 13;

void setup() 
{
  pinMode(outputPin, OUTPUT);
}

void loop() 
{
   digitalWrite(outputPin, HIGH);
}
```

Exemple d'utilisation : allumer ou éteindre une LED
Lien vers la doc : https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/
## analogRead()

On passe maintenant au monde analogique, qui permet de traiter des valeurs entre 0 et 5V !
Cette fonction sert à lire une tension sur un pin analogique, et la valeur renvoyée est un entier entre 0 et 1023. Pour connaitre l'équivalent en volts, deux options : 
- un calcul digne des plus grandes heures d'école primaire 
- utiliser la fonction map() : https://www.arduino.cc/reference/en/language/functions/math/map/

La syntaxe est la suivante : 

```c++
int analogPin = 3;    
int readValue = 0;


void setup()
{
}

void loop()
{
  readValue = analogRead(analogPin);  
  // do something
}
```

(On remarque que ce n'est pas la peine de déclarer le pin comme input)

Exemple d'utilisation : lire la valeur renvoyée par un capteur de distance infrarouge
Lien vers la doc : https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/

## analogWrite()

**Attention piège !**
On va envoyer une tension pseudo-analogique sur un pin digital, en utilisant une astuce que certains ont dû voir en prépa. En gros, on envoit une alternance de 0 et 5V suffisament vite pour que le composant en face ait l'impression de recevoir une tension entre les deux qui correspond à la valeur moyenne. C'est le fameux concept du **PWM**.

Tous les pins digitaux n'en sont pas capable, il faut donc s'assurer que le pin choisi est bien PWM.
En pratique, on donne en paramètre de la fonction un entier entre 0 et 255.

La syntaxe est la suivante : 

```c++
int outputPin = 13;
int pwmValue = 122;

void setup() 
{
  pinMode(outputPin, OUTPUT);
}

void loop() 
{
   analogWrite(outputPin, pwmValue);
}
```

Exemple d'utilisation : faire varier l'intensité d'une led, faire varier la vitesse de rotation d'un moteur...
Lien vers la doc : https://www.arduino.cc/reference/en/language/functions/analog-io/analogwrite/
**Il y a un bon nombre de spécificités avec le PWM, je vous encourage donc à aller bien voir la doc !**

## delay()

Étant donné que les instructions sont exécutées les unes à la suite des autres, il faut parfois jouer avec la dimension temporelle pour laisser allumée une LED, attendre quelque part dans le programme... 
Elle prend un argument en millisecondes, et bloque l'exécution du programme pendant ce temps là.
Voici un exemple, qui fait briller une LED pendant une seconde, puis l'éteint etc : 
```c++
int ledPin = 13;

void setup() 
{
  pinMode(ledPin, OUTPUT);
}

void loop() 
{
  digitalWrite(ledPin, HIGH);   
  delay(1000);                       
  digitalWrite(ledPin, LOW);    
  delay(1000);                       
}
```

Le fait que la fonction soit bloquante est un problème dès que le programme devient un peu plus compliqué, on peut alors passer à la fonction **millis()** (https://www.arduino.cc/reference/en/language/functions/time/millis/)
Lien vers la doc : https://www.arduino.cc/reference/en/language/functions/time/delay/

## Exemple de petit exo

Pour gagner en assurance avec des différentes fonctions, quoi de mieux que de les appliquer sur un petit exercice : un montage avec une LED et un potentiomètre, et un programme qui fait varier l'intensité de la LED en fonction de l'angle du potentiomètre.

# Un peu de debug

Dans un grand nombre de cas, ça ne fonctionne pas du premier coup (ni du deuxième d'ailleur ^^). Le mieux est bien évidemment de comprendre les messages d'erreurs qui apparaissent en bas, et sinon voici quelques conseils : 

## Compilation VS téléversement
Déjà, il est bon d'identifier si le problème vient du code lui-même ou de la communication avec la carte. Pour cela, on peut essayer de compiler le code, sans le téléverser, en cliquant sur le bouton avec un "tick" en haut à gauche. Si des erreurs apparaissent, c'est que le code est fautif (point virgule qui manque...).
Si tout se passe bien à ce niveau là, c'est que le problème vient de la communication avec la carte.

## Choisir le bon type de carte

Première possibilité : la compilation n'a pas été faite pour le bon type de carte. Pour le vérifier, aller dans Outils, puis Type de carte.

## Choisir le bon port

Autre possibilité, l'ordi ne trouve pas la carte, ou en tout cas le bon port n'est pas sélectionné. Aller voir dans Outils puis Port pour voir ce qu'il en est.
Si la carte n'apparait pas, tenter la méthode classique du "débrancher-rebrancher", voir même la technique du "changer de port USB" :smile:

# Quelques liens utiles

Le site officiel : 
- https://www.arduino.cc
- https://www.arduino.cc/reference/en/

Un blog bien fait : https://eskimon.fr

Cours sur le C : https://openclassrooms.com/courses/apprenez-a-programmer-en-c

Une liste de choses qui peuvent détruire l'Arduino : https://www.rugged-circuits.com/10-ways-to-destroy-an-arduino/
