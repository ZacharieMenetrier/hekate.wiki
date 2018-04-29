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