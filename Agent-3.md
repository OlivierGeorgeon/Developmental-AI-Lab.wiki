# L'agent qui pilotait une tortue

Excuter [l'Agent2 que vous avez fait précédemment](Agent-2) dans l'environnement TurtlePy.
Pour cela, modifiez `world.py` pour que votre agent intéragisse avec l'environnement [Turtlepy_enacter.py](https://github.com/OlivierGeorgeon/TestROS/blob/master/turtlepy_enacter.py).

L'environnement TurtlePy_enacter renvoie outcome 0 quand la tortue avance sans se cogner, et outcome 1 quand elle se cogne sur le bord de la fenêtre. Il peut être nécessaire d'agrandir la fenêtre avec votre souris pour voir le bord. 

![TurtlePy](https://user-images.githubusercontent.com/11695651/140096204-1518e200-fc1f-4f5c-9615-39a058fa4368.PNG)

_Figure 1: Les déplacements générées par TurtlePy-enacter dans l'environnement TurtlePy_

Créer un Agent3 en modifiant votre Agent2 pour qu'il puisse choisir parmi 3 actions: 0, 1 ou 2. 
Choisissez des valeurs hédonistes pour chaque interaction qui font que l'agent génère un comportement un peu intéressant dans l'environnement TurtlePy. 

Modifier le code de Agent3 pour rendre ses comportements encore un peu plus intéressants mais sans coder des présuppositions sur ses actions ni sur les outcomes. Il faut que votre agent génère des comportements intéressants même si on inverse les codes des actions et des outcomes dans l'environnement (mais on garde la possibilité d'adapter la table hédoniste).  