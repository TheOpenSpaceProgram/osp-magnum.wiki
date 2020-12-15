# The Entity Component System (ECS)

This repo uses ENTT: https://github.com/skypjack/entt

Entity Component System is a game engine architecture that had been gaining popularity in the game development industry for the past couple of years for good reason. This is better phrased as Entities, Components, and Systems, as it's commonly misunderstood as "a system of entities and components." Entities, Components, and Systems are separate ideas; but when put together, create a very flexible, high performance, and surprisingly simple way to structure a game (or any world consisting of 'things' that interact with each other and have common properties).

* Entity: An identifier to represent a 'thing' that can contain different kinds of components. Usually this is just an integer.
* Component: Raw data that can be associated with an entity. This can be a struct representing position, velocity, colour, health, etc... They are stored in contiguous arrays in memory.
* System: A function that iterates all entities that contain certain components. ie. "For every component with position and velocity, add velocity to position."

There's more nice resources on this topic:

https://medium.com/ingeniouslysimple/entities-components-and-systems-89c31464240d

In OSP, The Universe and ActiveScene are separate ECS worlds. The universe has components to represent planets and things common to celestial objects, and the ActiveScene has typical game engine stuff like meshes and rigid bodies.

## ActiveScene ECS

* **Entity**: ActiveEnt
* **Component**: structs prefixed with AComp
* **System**: classes prefixed with Sys

### System classes

Systems should really refer to the functions, but here they're classes. Classes implementing the `osp::active::IDynamicSystem` interface can be added into ActiveScenes at runtime, while using the ActiveScene's FunctionOrder to insert update functions.

Ideally, **systems are stateless**, or shouldn't be mutable once initialized; all state belongs in the Components. It should be possible to save/load the scene just by copying all the entities and component data. This is pretty tough to do with the Newton physics engine in SysNewton.

### Scene Graph

ActiveScene implements a scene graph hierarchy. Relationship between entities are stored in ACompHierarchy. Transformations are stored in ACompTransform, with transforms relative to parent. Creating ActiveEnt (`ActiveScene::hier_create_child`) will initialize with an ACompHierarchy by default.

### Code example: creating a cube

Using the SysDebugRender system

```cpp

// TODO: deal with imports and usings

void create_cube(ActiveScene &rScene)
{
    // create entity at root named "Cube"
    ActiveEnt cube = rScene.hier_create_child(rScene.hier_get_root(), "Cube");

    // Add and set transform component
    ACompTransform& currentTransform
            = rScene.reg_emplace<ACompTransform>(cube);
    currentTransform.m_enableFloatingOrigin = true;

    // Create cube mesh. THIS IS A MEMORY LEAK, but is example code
    Magnum::GL::Mesh *mesh = new Magnum::GL::Mesh(Magnum::MeshTools::compile(
                                        Magnum::Primitives::cubeSolid()));

    // This is a memory leak too
    Magnum::Shaders::Phong *shader = new Magnum::Shaders::Phong{};

    // Create the drawable, which is drawn by SysDebugRender
    CompDrawableDebug& cubeDraw = rScene.reg_emplace<CompDrawableDebug>(
                        cube, mesh, shader, 0x0202EE_rgbf);
}

```

## Universe ECS

* **Entity**: Satellite
* **Component**: structs prefixed with UComp
* **System**: trajectories?

### Satellite Types

Satellites have Types, which are registered at runtime through classes implementing the `osp::universe::ITypeSatellite` interface. The type of a Satellite is stored in the UCompType component as a pointer to an ITypeSatellite. A Satellite cannot have multiple types. Types determine what components a Satellite has. Simply, it describe whether a Satellite is a Planet, Star, Vehicle, or whatever.

### Code example

see "Cpp: How to setup a Solar System"

## Other notes

* Components can contain non-POD classes as long as they have move constructors and assignments.
* Entities cannot have multiple of the same component