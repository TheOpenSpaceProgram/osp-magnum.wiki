The Active Area is the main link between the Universe and the ActiveScene. Implemented in `osp::universe::SatActiveArea` along with `osp::universe::UCompActiveArea`. It is a Satellite that represents a small area in the universe that a game engine can handle. The Active Area Satellite will usually follow the player around as they explore the universe, allowing them to see and interact with nearby objects.

Multiple Active Areas can exist, making it possible to have distant objects with physics enabled. This can be useful for things like recoverable boosters, or to handle an in-orbit vehicle collision in the background. The way it's implemented might also simplify multiplayer.

## SysAreaAssociate

`osp::active::SysAreaAssociate` is a system that can be added to an ActiveScene to connect it to an Active Area Satellite. It is responsible for converting Satellites into physics-enabled game counterparts in the ActiveScene, known as 'activation'.

Support for different types of Satellites is added through creating classes with the `osp::active::IActivator` interface, used to implement activate and deactivate functions.

Activators in existence:
* `osp::active::SysVehicle` Activates `osp::universe::SatVehicle`
* `planeta::active::SysPlanetA` Activates `planeta::universe::SatPlanet`

TODO: For now, any "scanning for nearby objects" is not yet implemented, and it just loads everything in the universe.