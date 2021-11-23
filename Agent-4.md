# L'agent qui anticipait un peu mieux

Créer l’Agent4 qui apprend à anticiper les résultats de ses actions dans n’importe lequel des trois environnements 1, 2 ou 3. Faire en sorte que L'Agent4 utilise cette nouvelle capacité d'anticipation pour choisir les actions qui produisent des interactions positives.

L’agent 4 va donc devoir choisir sa prochaine action en fonction du contexte dans lequel il se situe.

Nous allons caractériser le contexte par l’interaction (couple [action, outcome]) qui a été effectuée au cycle d’avant. Il nous faut un tableau qui mémorise les couples [interaction(_t-1_), interaction(_t_)]. A la fin de chaque cycle _t_, l'agent enregistre une ligne dans ce tableau si elle n’existe pas déjà.

Le mécanisme prédictif de l’agent va se baser sur ce tableau pour anticiper l’interaction qu’il pourra faire au temps _t+1_ connaissant l’interaction qu’il a faite au temps _t_.

![Trace_agent_4](https://user-images.githubusercontent.com/11695651/142997477-f6fe1338-f097-454e-aa56-42f36c7d1844.PNG)

_Figure 1: Exemple de trace de l'Agent4 dans l'Environnement3._

Tester l'Agent4 dans l'environnement TurtlePy utilisé [précédemment](Agent-3). Il ne peut pas toujours anticiper qu'il va se cogner, mais quand il se cogne, il pourra anticiper que s'il essaie d'avancer encore, il se cognera à nouveau. 