**Name:**  PhysicsEngine

**Package:**  com.base.engine.physics

**Purpose:**  Controls the physics of the game.

**Component Attachments:**  [Collidable](Collidable)
                            [Physical](Physical)

**Methods:**  

    void integrate(float delta)   //Updates the forces of all Physical Components
    void simulate(float delta)    //Moves all Physical Components
    void generateComponents(float delta)   //Generates contacts based on the Collidables