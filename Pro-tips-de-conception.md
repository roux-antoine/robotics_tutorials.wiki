<!-- TITLE: Pro-tips de conception-->
<!-- SUBTITLE: Quelques conseils qui facilitent bien la vie dans OnShape-->

---
Auteur(s) : Antoine Roux, 
Relecture :
Niveau : Débutant

Disclaimer : ça risque d'être un beau bordel :satisfied:

---

# Remarques générales
L’idée de ce guide est juste de montrer quelques fonctions un peu plus avancées, pour se rendre compte des possibilités, gagner du temps, et surtout savoir quoi chercher dans l’aide ^^

- La première chose est d'avoir plusieurs onglets ouverts, avec par exemple les quelques pièces sur lesquelles on travaille, ainsi que les assemblages. Ça évite de tout le temps passer d'une pièce à l'autre ! 
- Pour encore plus s'y retrouver, travailler avec des dossiers est idéal (par exemple un pour la pince, un pour la base...), surtout quand le projet avoisine la centaine de pièces !
- Une fonctionnalité incroyable par rapport à SolidWorks est le fait qu'en cliquant sur deux entités, toutes les infos de distance imaginables sont calculées dans l'encart en bas à droite.
- Encore une fonctionnalité bien utile : on peut soit **Delete** une fonction/contrainte... auquel cas elle disparait pour de bon, ou alors la **Suppress**, ce qu'il fait qu'elle n'apparait plus, mais on peut la faire revenir en clic. 
# Pro-tips pour les pièces
## Au niveau des esquisses 
- Parfois les contraintes de distance ne suffisent pas ou alors ne sont pas optimales quand on dessine une esquisse, on peut alors se tourner vers les contraintes qui se trouvent en haut à droite en mode Sketch : **coincident**, **concentric**...
- Pour savoir si des entités de l'esquisse sont contraintes, il suffit de regarder leur couleur : 
		- bleu = non contraint
		- noir = contraint
		- rouge = contraintes incompatibles
  Et si une dimension apparait en grisé, c'est qu'elle est déjà contrainte par une autre dimension ou autre
- Pour voir quelles sont les contraintes sur une entité (par exemple une arête, un point...), il suffit de **garder la souris dessus quelques secondes**. On peut alors les supprimer si besoin (sans avoir à supprimer l'entité géométrique complète)
- De même, si on veut par exemple placer le centre d'un cercle au milieu d'une arête par exemple, il suffit, au moment de créer le cercle, de garder la souris autour du point remarquable qu'on cherche. Il devrait apparaitre entouré d'un petit carré.
- En mode esquisse aussi on peut faire des **symétries**, ce qui permet parfois d'aller deux plus vite ! C'est aussi une bonne occasion pour s'entrainer à utiliser les lignes de construction (c'est à dire sélectionner le mode pointillé, puis tracer la ligne)
- Les fonctions de **répétitions linéaire et circulaire** (le petit bouton avec quatre carrés dans la barre du haut) pemettent quand à eux de "copier-coller" une esquisse qui se répette.

## Au niveau de la génération de matière 

- Pour générer des trous (pour les vis par exemple), il y a un utilitaire avec plein d'options (bouton avec le cube percé), mais le plus simple est de les faire avec des esquisses circulaires ^^
- Si un extrude passe de couleur rouge, c'est qu'il y a quelque chose qui ne va pas. Bien souvent c'est que le contact entre la matière générée et la pièce existante se fait mal. Dans ce cas, le mieux est de tenter les options **Merge scope** dans la boite de dialogue.
- La symétrie est toujours votre amie :smile:
- Pour faire un trou dans un congé (pour faire passer un écrou par exemple), il est pratique de changer le sens de l'extrude, avec la double flèche dans la boite de dialogue : 

![Trou Dans Conge](/uploads/tutos-cao-vrac/trou-dans-conge.png "Trou Dans Conge")

- Pour faire facilement une pièce en deux parties, ça peut valoir le coup de la faire monobloc au début, puis de la scinder avec l'outil **Split**

# Pro-tips pour les assemblages

- Étant donné que les assemblages deviennent vite chargés, changer les couleurs et la transparence des pièces permet de s'y retrouver plus facilement, en plus d'apporter un esthétisme certain ^^
- On peut rendre des pièces transparentes si elles gênent pour voir ou même pour sélectionner des surfaces à contraindre
- La fonction **Edit in context** (accessible par clic-droit sur une pièce) permet de dessiner des esquisses, des extrudes etc en s'appuyant sur les autres pièces de l'assemblage. Idéal pour faire des trous les uns en face des autres sur deux pièces par exemple.
- Si deux pièces sont contraintes mais que la contrainte n'apparait pas dans l'arbre à gauche, c'est probablement qu'elle a été définie dans un sous assemblage
- Si des contraintes deviennent rouges, c'est qu'elles sont incompatibles et donc que le montage est hyperstatique (encore de la SI ^^). Dans ce cas, tirer parti de l'option **Suppress** pour se débarasser des contraintes incriminées jusqu'à trouver celle qui pose problème.
- Quand on créé une contrainte, on peut lui définir des bornes, à l'aide du bouton **Limits**. C'est utile pour qu'une pince ne tourne pas à 360° mais juste dans sa plage de 180° par exemple.
- On peut définir des configurations particulières dans l'assemblage, à l'aide du bouton **Named positions**. Ainsi, on peut passer d'une configuration à l'autre juste en cliquant sur un bouton, plutôt qu'en ayant à bouger à la main les pièces etc.
