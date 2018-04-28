The system is organized around a shared map/area upon which gameplay happens. In diegetic terms, each map is a "scene".



# Local map
The local map is composed of a **tilemap** and a list of **entities** occupying it.

## Gamestate
The local map maintains a Gamestate, containing the aforementioned tilemap and list of entities, but also the list of all actions performed in the last turn.

## Drawing
The drawing system is completely independant from gameplay and cannot influence it. It can re-create the events of the last turn by reading the Gamestate.

## Tactical
Tactical mode makes the main turn-based gameplay loop slow down to individual actions. Each character in an intiative queue can perform one action before ceding the initiative.

### Combos
A goal of the system is to have potential interactions, such as fire burning oil.




# Entity system
Entities are made of **components**. For example, `position = {x = 4, y = 9}` is a component and will be an element of the entity table.

**Systems** will then iterate over the entities and apply only to the entities with the correct components. For example, removing the `move` component from an entity will make it immobile.

## Abilities
**Abilities** will be **Components**. They are the only allowed way to influence the gamestate : an entity must use an Ability to do so.

# Ancilliary systems
"Ancilliary" means thoses systems have weak reliance on the main gameplay map and can be worked on somewhat independently.

## Dialog
Dialog will be integrated in the gameplay and can call Abilities.

A custom file standard will be implemented.

## Campaign
A graph-based system to link together arena/maps.