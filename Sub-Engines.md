**Example:** [Engine Format](Engine Format)

**[Animation Engine](Animation Engine):** The animation engine animates meshes to make them look more alive.
* Provides animation
* **NOTE: the animation engine is untested and may not work!**

**[Audio Engine](Audio Engine):** The audio engine manages all sounds, music, and effects in the game world.
* Provides audio
* Decides what music should be playing
* Handles volume

**[Core Engine](Core Engine):** The core engine provides the basic functionality of all other engines and allows communication between other sub-engines.
* Provides basic math
* Starts and stops all other sub-engines
* Runs at the start of the program
* Insures proper initialization of engine components.
* Cleans up ram at program end

**[Physics Engine](Physics Engine):** The physics engine manages all collisions, reactions, particles, and forces in the game world.
* Provides collisions
* Causes movable objects to move properly
* Simulates forces

**[Rendering Engine](Rendering Engine):** The rendering engine manages all of the graphics in the engine.
* Provides visuals for the game
* Creates the GUI
* Allows for camera functionality
