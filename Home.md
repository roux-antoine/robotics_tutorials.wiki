<!-- TITLE: Bonnes Pratiques de conceptions -->
<!-- SUBTITLE: Quelques bonnes pratiques pour avoir des pièces et assemblages compréhensibles, facilement modifiables et imprimables -->

---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Intermédiaire

---

Voici quelques réflexes bien pratiques quand on fait de la CAO, pour que les pièces et assemblages soit compréhensibles par une autre personne, puissent être modifiés facilement et s'impriment sans peine. Bien souvent la CAO fonctionne sans ces conseils mais c'est moins propre :satisfied:


# Bonnes pratiques quand on conçoit une pièce

- Utiliser le plus possible les options de fin d’extrusion « intelligentes » : **Up to next**, **Up to face**… Ça évite d'avoir à modifier toutes les extrusions si on change une dimension par exemple
- Ne pas oublier comment la pièce va être fixée aux autres -> trous pour les vis
	- Dans 99% des cas, des vis **M3** suffisent (sauf pour les petits servos qui sont en **M2**)
	- Si le trou fait 3mm, il faudra visser dans la pièce pour que la vis rentre -> à éviter
	 - Pour que la vis rentre en ayant à visser un peu, en évitant le jeu : 3.4 mm
	- Pour que la vis rentre sans avoir à visser, avec un peu de jeu : 3.8 mm
	- Idem pour les M2, un diamètre de 2.5 mm est une valeur cohérente
	- Réfléchir à la longueur de la vis nécessaire, parfois on se retrouve à devoir prendre des vis de 60 mm de long
- Attention au piège que représente le zoom infini en CAO : parfois on ne se rend pas compte que des dimensions (épaisseurs, jeu entre deux pièces mobiles) est trop petit. En pratique, une paroi de moins de 2 mm va difficilement tenir.
- Bien penser à laisser de la place ou des trous **pour que les cables passent** (surtout vrai pour les servos, les MCC ou autres capteurs). Cf le guide sur les conseils de conception mécanique.

- On peut toujours ré-usiner une pièce imprimée en 3D mais bien souvent on l’abime et la fragilise (le plastique fond…).


# Bonnes pratiques quand on conçoit un assemblage

- Travailler en assemblant des **sous assemblages**. Rien de mieux pour s'y retrouver et ne pas avoir 300 contraintes dans le panneau de gauche ! (oui oui, un assemblage de robot peut avoir 300 contraintes ^^)
- Quand on définit les conraintes entre pièces, contraindre par rapport à quelque chose de cohérent (genre la base), comme ça il n’y a pas une « chaine » de contraintes
- Utiliser des **couleurs et la transparence** (c’est plus joli, mais surtout on s’y retrouve mieux et ça facilite la communication :smile:)
- Pour faire un assemblage serré entre deux pièces cylindriques (par exemple un axe et la bague intérieure d’un roulement), ça peut valoir le coup de prévoir un peu large (1 mm de jeu) et de compléter avec du scotch autour de l’axe. C’est un peu sale mais ça évite de devoir rentrer les axes au marteau ^^
- Vérifier qu’il a bien de l’espace pour que les vis / écrous passent (puisqu'en général on a la flemme de les représenter)
- **Vérifier si c’est montrable** : 
	- Prendre mentalement les pièces une-par-une et voir dans quel ordre on les assemblerait
	- Se demander si on pourra bien faire passer les vis / tournevis / clés…