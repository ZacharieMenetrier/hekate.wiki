Some random musings that do not fit anywhere else.

This page is a notepad for us and should not be regarded as actual infos.

# Visualizer

Each entity has a graphical proxy.

Each ability has a visualizer that will return a list of visual functions, taking graphical proxies as argument.

Then, the main visualizer will execute these functions with the appropriate graphical proxies as arguments.

# Controller
The main visualizer takes as input a list of all actions of this turn and will draw them one after the other.

This is managed by a **Controller**. The controller maintains a list of units in order of initiative and is the arrival point for decision.

Players (and AI) take decisions and sen them to the controller *when it is their turn*. They can read the initiative list.

# AI

When the current initiative is to an unit the AI controls, it will take a decision.

## Global AI

Each unit has an independant AI, but it also has a *referent_switch*. When a switch is activated, the unit will no longer use its own AI so as to recieve orders from another AI object. This is useful to implement "leader" behavior with one unit controlling multiple others.

# New system architecture

Drop the controller system.

by ChienBleu
- Le programme contient une liste d'entités.
- Les entités sont appelées à agir les unes après les autres
- Les entités sont constituées de composants
- Les composants contiennent des valeurs et des fonctions
- Les fonctions des composants sont déléguées à travers les entités
- Seuls les fonctions des composants peuvent manipuler les valeurs des composants
- Les valeurs des composants sont tout ce qui constitue l'état du jeu
- Certaines fonctions des composants sont des terminateurs, they consume the entity's "action point" so it knows its turn must end

Each entity has a 3 or 5 phase turn to allow for actions to occur before others (priority) such as panic or poison.

Pour l'IA, alors il faut que les entités non-IA soient "rattachées" à l'IA. Chacune a un composant "je reçois mes ordres de" qui va solliciter l'IA (ou un chef) ou le joueur pour ses instructions