**Name:** GameObject

**Location:** com.base.engine.core

**Header:** public class GameObject implements Activatable

**Extends:** N/A

**Implements:** Activatable

**Fields:** N/A

**Constructors:**

    GameObject()

**Methods:** 

    void addChild(GameObject)   //adds a child to the object
    void removeChild(GameObject)   //removes a child from the object
    void addComponent(GameComponent)   //adds a component to the object
    void removeComponent(GameComponent)   //removes a component from the object
    Transform getTransform()   //Used to get the transform of the object