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


Quentin : Le controller est un middle man qui permet à des systèmes non-entité d'influer sur le gamestate, de vérifier chaque action et de gérer l'action queue, et enfin de visualiser facilement en appelant les visualiseurs lui-même.
En gros le controller est une higher order function


Zach : les entités ne sont pas des NPC, elles ont des fonctions qui peuvent être appelées à des moments arbitraires pour influer sur le gameplay

Quentin : Ah ok donc effectivement tu peux avoir un système sous forme d'entité
Donc ça me va
Mais Je sais pas trop comment formuler ça, disons que j'aime bien l'idée d'un wrapper autour de cette queue d'actions qui peut justement comme tu le dis appeler les visualiseurs et éventuellement (pour évolution) faire un contrôle sur les actions appelées. Pour moi c'est ça un controller.

AU FINAL :
Controller : ce sera jsute un module qui regarde passer les actions et qui appelle les entités et qui éveneuellement enregistre les actions lui mêmes

en fait même le module controller devrait avoir pour unique objectif d'appeler les callbacks des entités ce serait pas mal
quand c'est leur  tour, quand une action est prise etc


Queue d'actions devient queue de visualisation car on ne peut pas demander à une untié de choisir une action tant que les précédents qui pourraient l'influencer ne seront pas exécutées.

Les fonctions de visualisation influent seulement sur les graphical proxies

# Probable engine constitution
- Components hold raw data
- Entities are lists of componants
- A cluster is a list of entities
- A tile is a number
- A tilemap is a matrix of tiles
- Worlds hold one cluster and one tilemap
- The turn pointer points out the current entity in the cluster
- The save is a world name and a turn pointer
- The gamestate holds a cluster, a tilemap and the turn pointer
- The gamestate is responsible for modifying turn pointer
- Components can be associated with behaviors
- Behaviors contain functions that may modify the gamestate
- Behaviors may contain callbacks
- When a function is called on an entity, all behaviors callbacks are delegated the call
- When a behavior modify the gamestate it should do it through the controller
- Components communicate through callbacks by the controller

## Behaviors 
ATTENTION : action.lua n’est pas un composant, action.lua est un behavior qui sera appelé par toutes les entités qui ont un composant ‘action’

Les composants ne contiennent pas de code. Les composants appellent les behaviors (des fonctions) qui portent le même nom qu'eux.