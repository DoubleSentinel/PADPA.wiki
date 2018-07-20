# Planet logic
1. Mesh
    * In accordance with the _Click to move & Pathfinding_ section lower down the page, the mesh generation should be an even grid so an icosahedron is the most appropriate solution for the use case

2. Gravity
    * The Unreal Engine global gravity for this project has been set to 0 as it is unidirectional and we intend on having localized gravitational fields
    * Sphere of influence
        * radius that's a multiple (>1) of the planet's radius
        * elements caught within this sphere _belong_ to the planet in a light sense
        * pathfinding applies only to units in the sphere of influence
        * when a player enters the sphere of influence of a planet, the camera locks onto this planet's center
    * Gravitational pull is applied to an object O with respect to the planet P with the following rule:

         `force = (O.world_location_vector - P.world_location_vector) * P.gravitational_pull_scalar`
        * this force is applied on every frame

# Camera
1. Locking
    * Locked: the camera is locked looking at both the player and the center of the planet
        * Movement mode switches to _WASD_
        * the camera can be slightly moved in a direction with the mouse, still looks at the center
    * Unlocked: the camera is free to be moved around but still looks at the center of the planet
        * Movement mode switches to _click to move_
        * the camera can be controlled with WASD
    * Toggle: a key is pressed to lock or unlock the camera on the player depending on the current state
    * Hold: a key is pressed and held down to lock the camera on the player

# Click to move & Pathfinding
* TODO for Quentin

# WASD