# L'agent qui préférait les interactions positives 
(sauf s'il s'ennuie)

L’agent 2 doit choisir préférentiellement les interactions qui ont une valeur hédoniste positive, sauf s’il s’ennuie, auquel cas il préfère faire une action différente même si elle conduit à une interaction de valeur négative. 

Dans la trace, on doit donc voir que l’agent répète plusieurs fois une action qui produit une interaction positive jusqu’à ce qu’il s’ennuie. Ensuite, il fait une seule fois une action différente qui produit une interaction de valeur négative. Ensuite, il fait à nouveau plusieurs fois l’action qui produit une interaction de valeur positive (Figure 1). 


![Trace_anticipation_ennui_hedoniste](https://user-images.githubusercontent.com/11695651/98084964-e7488680-1e7c-11eb-901a-5f3b6003c432.PNG)
_Figure 1. Noter que pendant les 4 premiers cycles d'interaction, l'agent n'essaie pas action 1 car il ignore encore qu'elle produit outcome 1 qui correspond à une interaction de valeur hédoniste positive._

Tester votre agent dans Environment1 et dans Environment2, et en modifiant la table des valeurs hédonistes d’interaction, par exemple  `hedonist_table = [[1, -1], [1, -1]]`