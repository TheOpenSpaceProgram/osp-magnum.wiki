This example can help you understand how to use the Universe. This minimal example creates a universe, adds a planet to it, and just leaves it to do nothing.

```cpp
#include <osp/Universe.h>
#include <osp/OSPApplication.h>
#include <osp/Trajectories/Stationary.h>
#include <planet-a/Satellites/SatPlanet.h>

#include <iostream>

// contains an osp::universe::Universe
osp::OSPApplication g_osp;

int main(int argc, char **argv)
{
    // so we don't have to write long names each time
    using osp::universe::Universe;
    using osp::universe::Satellite;
    using osp::universe::TrajStationary;
    using osp::universe::UCompTransformTraj;
    using planeta::universe::SatPlanet;
    using planeta::universe::UCompPlanet;

    // Universe is already initialized for us in g_osp
    Universe& uni = g_osp.get_universe();

    // Register the existence of planets into the Universe. SatPlanet represents
    // all the universe's planets, not a single instance.
    SatPlanet &typePlanet = uni.type_register<SatPlanet>(uni);

    // Create Stationary Trajectory with positions relative to the universe's
    // root.
    // Trajectories manage how Satellites added to it move. It also determines
    // what their positions are relative to.
    // This trajectory is boring, and doesn't move anything, cool orbits don't
    // exist yet.
    TrajStationary &stationary = uni.trajectory_create<TrajStationary>(
                                        uni, uni.sat_root());

    // Create a blank Satellite. Note that Satellite is an ECS entity; it's just
    // an unsigned int on the inside. This isn't a reference, and is more like
    // an array index
    Satellite planet = uni.sat_create();

    // Make the satellite into a planet. add_get_ucomp will set the type of the
    // Satellite to a Planet, and will add needed ECS components, such as
    // UCompPlanet, which is planet data
    UCompPlanet &planetPlanet = typePlanet.add_get_ucomp(planet);
    
    // Now that we have a planet, we can set some of its properties
    planetPlanet.m_radius = 128;

    // Get the planet's UCompTransformTraj component. Every Satellite has this.
    UCompTransformTraj &planetTT
            = uni.get_reg().get<UCompTransformTraj>(planet);

    // Set position to (0 meters, 2000 meters, 0 meters)
    // 1024 units = 1 meter
    planetTT.m_position = {0l, 1024l * 2000l, 0l};

    // name the planet
    planetTT.m_name = "A boring new planet";

    // Add the planet to the stationary coordinate system
    stationary.add(planet);


    // maybe do something interesting here, but for now that's it.

}


```