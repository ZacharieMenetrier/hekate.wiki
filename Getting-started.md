Long story short : This framework make heavy use of redirecting callbacks to components in a scene.

Let's get more into the detail.

# A component

A component is a class that is called by the game engine and other components. As a class (in a programming sense) it holds values and methods once instanced. Components are used to compose logic elementary bricks in the game.

# The entity-component couple

Instanced components are identified by two things. The name of the snippet and an entity ID. The key to reference an instance of a component is simply those two strings attached by two underscores (e.g. "bob__health").

# The world

The world is a scene that holds all the instanced components. To be instanced, the components are saved in a specific file. As now it is possible to create new components by directly editing this file.

    bob__health = { __entity = "bob", __name = "health", life_point = 12},

Once added, the world will automatically load the data and associate it with the corresponding snippet in an OOP fashion.

# The controller

The controller is a module that is used to make calls on components. It just simplifies the need to call all the component in the world to do specific task, like update themselves every frame for example.

# Creating a component

To be associated with the data, the code needs to be placed in the component folder of the resource folder.
It must be inheriting from the base class "Component".

Let see an example.

    local Component = require "resource/component/component"
    local Health = Component:new()
    return Health

All the callbacks of LÖVE are transmitted to the components. **Be careful when naming methods in new components as this lack of specificity may lead to surprising behavior.** For example if a method of your component is named update it will be called every frame of the game. You should totally be aware of the naming of the callbacks that may occur now or in the future. This system may seem hazardous, but is a drawback we are willing to accept for the sake of code exposition. It is common and convenient in video games that different parts of code exchange a lot of information.

Let's imagine for example we want to get all the life points of all the components in the world. We would add a new method to our previous example.

    local Component = require "resource/component/component"
    local Health = Component:new()
    function Health:get_life_point()
        return self.life_point
    end
    return Health

And from everywhere in the code we could just call :

    local controller = require "src/controller"
    local life_points = controller.call_world("get_life_point")

Here the results will be returned as a table with couple "entity__name" as keys and with life points as values. Note that all components that may have a "get_life_point" method would be part of the result too.

It is recommended to separate the method that could be called through the controller in a very "messaged" way from the method that could be called directly from a component reference. For this you could use two underscores to differentiate them.

    local Component = require "resource/component/component"
    local Health = Component:new()
    function Health:get_life_point()
        return self.life_point
    end
    function Health:__set_life_point(life_point)
        self.life_point = life_point
    end
    return Health

By doing that you remember and avoid function to be called from everywhere and make a mess in your logic.