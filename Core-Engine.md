**Name:**  CoreEngine

**Package:**  com.base.engine.core

**Purpose:**  This sub-engine controls all of the other sub-engine.

**Component Attachments:**  [Updatable](Updatable)

**Methods:**  

    void World.update(float delta)  //This method isn't actually in this file
                                    //Instead go to com.base.engine.core.World
                                    //This method updates all Updatable components

    void run()                      //This IS the frame. Calls the methods of all sub-engines.