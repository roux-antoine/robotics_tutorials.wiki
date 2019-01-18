<!-- TITLE: Suite Arduino -->
<!-- SUBTITLE: Les fonctionnalités un peu plus avancées d'Arduino -->

---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

---

Voilà quelques notions un peu plus avancées que juste les I/O de base :smile:
# La communication série
C'est toujours pratique de connaitre l'état de variables au cours du déroulement du programme (et même pour débugger à base de `print` et autres `cout` ^^) et du coup Arduino propose quelques fonctions pour faire communiquer la carte avec un ordi.

## Initialiser la communication 

Il faut tout d'abord initialiser la communication, à l'aide de la fonction `begin()` : 

```c++
void setup()
{
  Serial.begin(9600);
}

void loop() 
{
	//do something
}
```

Le paramètre (ici 9600), correspond à la vitesse de communication, en **baud**. À un facteur d'encodage près, c'est homogène à des bits/s (le cours de réseaux de 2A l'explique bien, mais il y a sûrement de quoi comprendre sur internet). Les différentes vitesses possibles sont décrites dans la doc.

## Envoyer des infos

Maintenant, il faut envoyer les données de la carte à l'ordi, et pour cela, on a les fonctions `print()` et `println()`  : 

```c++
void setup() 
{
  Serial.begin(9600); 
}

void loop() 
{
  Serial.print("Hello world"); 
  Serial.println("Hello planet"); 
}
```

Grosso modo, `print` affiche le message (ou une valeur de variable...) sans retour chariot, et `println` avec un retour chariot (*aka* un retour à la ligne).

Il faut faire super attention aux options données, car de base les deux fonctions tronquent à deux décimales par exemple. Du coup, si ce qui est affiché ne semble pas logique, une seule solution : https://www.arduino.cc/reference/en/language/functions/communication/serial/print/ ! (ce serait dommage de passer du temps à débugger la méthode de debug ^^)

## Afficher les infos envoyées

C'est bien beau d'envoyer les infos que l'on veut, mais où pouvons-nous les lire ?
Deux options pour cela : 
- le moniteur série
- le traceur série

### Le moniteur série

On y accède via le bouton avec une loupe en haut à droite (ou alors dans Outils, puis Moniteur Série). 
Tout ce que l'Arduino envoit via les `print` et `println` y est affiché (à condition d'avoir séléctionné la même vitesse de communication dans le menu déroulant que dans le code).

### Le traceur série

On y accède via Outils, puis Traceur Série. 
Cette fois ci, les nombres envoyés par la carte sont tracés en temps réel, ça donne souvent une vision plus claire quand on observe les valeurs de distance renvoyées par un capteur par exemple.
(je ne sais pas trop ce qui se passe si des caractères arrivent, mais j'imagine qu'il faut éviter ^^)

## Et dans l'autre sens ? 

On peut aussi envoyer des messages depuis l'ordi vers la carte au cours de l'exécution, aller voir la doc pour plus d'infos : https://www.arduino.cc/reference/en/language/functions/communication/serial/


# La bibliothèque Servo
Sans grande surprise, elle sert à piloter des servo-moteurs, aller voir le guide sur les servo pour plus d'infos :smile:
# Les interruptions
## Principe général

Parfois, on ne veut pas avoir à lire "explicitement" une valeur (avec digitalRead par exemple). On aimerait bien que dès que la tension sur le pin change, un bout de code quelque part se charge de mettre à jour une variable. 
Et bien quelle chance, Arduino a tout prévu avec les **interruptions** ! 

## Pins interruptibles

Tous les pins ne sont pas capables de gérer les interruptions, et on appelle ceux qui le sont des pins **interruptibles**. Il y en a par exemple 2 sur la Uno, 6 sur la Mega, tous sur la Due... 
Il faut donc faire bien attention lorsqu'on souhaite utiliser des interruptions, car ces dernières ne fonctionneront absolument pas si elles ne sont pas sur de tels pins ! (on s'est déjà planté dans le passé...)

## "Attacher" une interruption

Pour dire à l'Arduino que l'on souhaite utiliser des interruptions sur tel ou tel pin, on a besoin de la fonction `attachInterrupt()` : 

```c++
int interruptPin = 2;
volatile int counter = 0;

void setup() 
{
  pinMode(interruptPin, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(interruptPin), increment, CHANGE);
}

void loop() 
{
  // do something
}

void increment() 
{
  counter ++;
}
```

En gros, on dit qu'on veut  : 
-  une interruption sur tel numéro de pin 
-  que la fonction à appeler s'appelle `increment()`
-  qu'elle doit être appelée quand l'état change. Les options possibles sont : LOW, CHANGE, RISING, FALLING

Il y a un certain nombre de subtilités, je vous invite donc à aller voir la doc pour plus de précisions : https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/

**--- ATTENTION ---**  
Subtilité suffisamment importante pour être notée quand même : comme le nom l'indique, une interruption arrête tout ce qui tourne... notamment les horloges ! Du coup, pas de fonctions  `delay()`,  `millis()` ou n'importe quoi qui compterait à partir de l'horloge... D'où l'intérêt de faire les fonctions d'interruption les plus courtes possibles pour pas perturbé le code "normal" (par exemple : la fonction d'interruption enregistre une valeur dans une variable qui sera traitée plus tard).
**--- FIN DU ATTENTION ---**  

## Exemple pratique : les encodeurs

L'utilisation la plus fréquente des interruptions est les encodeurs, pour lesquels l'état du pin peut changer plusieurs centaines de fois par seconde ! Aller voir le tuto sur les encodeurs pour une présentation complète :smile:

# La gestion du temps

On a vu dans le tuto précédent la fonction `delay()`, qui a la fâcheuse caractéristique de bloquer l'exécution du programme. Dans un bon nombre de cas, ce n'est pas souhaité, ou alors on veut juste savoir le temps écoulé depuis le début du programme par exemple. 

Pour cela, on fait appel à `millis()`, qui renvoit tout simplement le nombre de millisecondes écoulées depuis le boot de l'Arduino : 

```c++
unsigned long time;

void setup(){
  Serial.begin(9600);
}
void loop(){
  Serial.print("Time: ");
  time = millis();

  Serial.println(time);    
  delay(1000);            
}
```

**--- ATTENTION ---**  
La valeur retournée par `millis()` est possiblement très grande ! Il faut donc absolument la stocker dans un *unsigned long* . 
On a fait l'erreur en 2017 (avec à la clé un robot qui ne démarre pas...) et on se demande si le même problème ne s'est pas reproduit en 2018 (de nouveau un robot qui ne démarre pas...)
*Note supplémentaire* : attention, toutes les cartes n'ont pas les mêmes tailles mémoires... Par exemple sur une Arduino UNO, les variables sont codées sur 16 bits, donc les *long* n'auront pas la même taille que sur une Mega à 32 bits...

**--- FIN DU ATTENTION ---**  

Un exemple de code qui tire parti de `millis()` : https://www.arduino.cc/en/Tutorial/BlinkWithoutDelay

Si les millisecondes ne sont pas assez précises, il suffit de passer à la fonction `micros()`, qui fait la même chose avec les microsecondes.


# Autres tips

- on a remarqué que les pin analogiques peuvent se perturber les uns les autres : des variations de tensions sur un pin entrainent des petites variations (une quinzaine de millivolts), mais ça peut avoir son importance
- les mesures sont toujours **bruitées**, c'est donc un bon réflexe de faire une **moyenne sur quelques valeurs** avant de comparer à un seuil par exemple. Pour savoir le nombre de mesures nécessaires, on peut tracer le signal dans le traceur série et voir à quel point le bruit est important.

# Quelques liens utiles

Le site officiel : 
- https://www.arduino.cc
- https://www.arduino.cc/reference/en/

L'aide pour la communication série : https://www.arduino.cc/reference/en/language/functions/communication/serial/

L'aide pour les interruptions :  https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/

L'aide pour millis() : https://www.arduino.cc/reference/en/language/functions/time/millis/

Un blog bien fait : https://eskimon.fr