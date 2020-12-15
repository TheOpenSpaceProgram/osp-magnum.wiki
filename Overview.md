The real world solar system is about 9 billion km in diameter. Now how does one make a Game Engine that supports world sizes this huge? There are many problems to deal with, such as floating point precision, and being prone to badly structured code. A solution: cut up the problem, and only load small nearby sections of a larger world to the game engine.

This leads to the two main sides of OSP: the **Universe** section and the **Active** section:

* The Universe section is centered around the `osp::universe::Universe` class. It stores data of Planets, Vehicles, and other objects in space (known as **Satellites**), and also simulates their orbits.

* The Active section is pretty much a Game Engine. It is centered around the `osp::active::ActiveScene` class, and handles things like rigid body physics and rendering.

Both of these sections can be used like a library and are also independent of each other. Universe can be setup like a normal orbit simulator, and the ActiveScene can be used like a normal game engine. Classes can interface both an ActiveScene and a Universe, such as `osp::active::SysAreaAssociate`, which can 'activate' a Universe's Satellites into a representation in the ActiveScene.

Both Universe and ActiveScene use an Entity Component System (ECS). see "[Using-the-Entity-Component-System](Using-the-Entity-Component-System)"

Universe and ActiveScene also can't really be executed on their own, so there is also the **Application** section with the main method. The Application implementation can vary, but will generally deal with managing a Universe and ActiveScene, loading resources, game windows, 
OpenGL context, etc...