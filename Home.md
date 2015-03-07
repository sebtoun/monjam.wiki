# Monjam #1

## Idée générale

Monjam #1 est un action/rogue-like dans lequel le joueur devra monter une tour étage par étage pour en atteindre le sommet et délivrer ce qui s'y trouve. La tour, les étages et le but de la quête sont généré aléatoirement afin que chaque partie soit différente.

##Gameplay

###Caméra
* Monjam #1 est en vu top-down : la caméra est placée au dessus des niveau, et regarde directement sous elle, suivant une trajectoire perpendiculaire au sol.
* La caméra suit un point se situant le personnage et le réticule de visé (voir **Contrôle**).

###Personnage Joueur
* Le personnage contrôlé par le joueur peut s'orienter, se déplacer, ramasser ou utiliser un équipement.
* Le joueur peut choisir la direction à laquelle son personnage fait face.
* Le déplacement se fait dans toutes les direction, et est limité par le décor et les ennemis. Se déplacer dans la direction opposée à celle à laquelle le personnage fait face est moins rapide qu'avancer dans cette direction.
* Le joueur peut ramasser des équipements (voir **Équipement**).
* Utiliser un équipement permet d'en appliquer l'effet. L'effet dépend entièrement de l'équipement.
* Le joueur ne peut pas porter plus de deux équipements en même temps. En ramasser un nouveau alors qu'il en possède déjà deux remplacera l'un de ceux qu'il porte.
* Le joueur peut équiper une armure. Il n'est pas possible d'équiper plus d'une armure à la fois.
* Si le joueur se déplace sur une armure au sol, celle-ci viendra automatiquement remplacer celle qu'il a équipé si ses caractéristiques sont meilleures (voir **Armures**).
* Une armure déséquipée de la sorte atterrit au sol, et pourra être récupérée plus tard.
* Si le joueur n'a pas d'armure, un coup suffit à le tuer.
* Le joueur peut porter un chapeau. Un chapeau est purement cosmétique.
* Ramasser un chapeau consiste à se déplacer dessus. Un chapeau ramassé rejoint la liste des chapeau équipable entre deux partie.

###Contrôles

####Clavier/Souris
* Le joueur peut utiliser les touches fléchées ou ZQSD pour déplacer son personnage dans huit directions différentes.
* La souris permet de déplacer le réticule de visé autour du personnage, sur cercle fixe autour de ce dernier.
* Le clique gauche permet d'utiliser le premier équipement, le clique droit le second.

####Manette
* Le déplacement se fait à l'aide du stick gauche.
* Le réticule est déplacé à l'aide du stick droit.
* Les gâchettes gauche et droite servent à utiliser les équipements portés.

####Généralités
* Maintenir un bouton associé à un équipement alors que le personnage se trouve sur un équipement au sol permet d'assigner ce bouton à l'équipement au sol (et donc remplacer celui qui était déjà assigné au bouton, le plaçant ainsi au sol; si effectivement le bouton était déjà assigné).

###Équipements
* Les équipements sont des objets que le joueur emporte avec lui dans le donjon.
* Ils ne sont pas gardés entre les parties.
* Les équipement sont des objets utilisable, ayant des effets qui leur sont propre. Pour les utiliser, voir **Contrôles**.
* Voir la [Liste des équipements](https://github.com/sebtoun/monjam/wiki/Liste-des-%C3%A9quipements).

###Armures
* Les armures possèdent une résistance, qui indique le nombre de coups qu'une armure peut recevoir avant d'être détruite.
* Une armure détruite est automatiquement déséquipée, et disparaît du jeu.