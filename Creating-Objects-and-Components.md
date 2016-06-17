
The engine uses an Object-Component system; meaning that almost everything in the game world is an “[object](Glossary)” that contains “[components](Glossary)” where the object acts as a container while components do the calculations. 


**Needed Software:**
* The engine
* An IDE or Text Editor



**Instructions:**

I will create these instructions along side an example for easier understanding. The example will cover the creation of a simple timer object and component.

1. First, start off by creating a new class for our object. You will probably want to place this file in the “game” package (Not to be confused with the “com.base.game” package). For the example we will name it SimpleTimerObject.




2. Next, our object class will extend the class [GameObject](Game Object). You will probably have to import the GameObject class. The object could also extend from a class that extends from GameObject, as long as the class is an instance of a GameObject.

        import com.base.engine.core.GameObject;

        public class SimpleTimerObject extends GameObject


3. Now that our object is set up we will make our component. You can create a new class file or include the component in the object’s file (It is a good idea to place new component files in the com.base.engine.components package). We will go ahead and make a new file named SimpleTimerComponent.




4. Next, we must make our component extend [GameComponent](Game Component) (or a class that is an instance of GameComponent). In addition, you should also implement any [Component Attachments](Component Attachments) that will be needed. Component Attachments allow the sub-engines to collect the Component and apply appropriate functions. In our example we will be using the Component Attachment “[Updatable](Updatable).” This will allow our component to be updated every frame with the time between frames.

        import com.base.engine.components.GameComponent;
        import com.base.engine.components.attachments.Updatable;

        public class SimpleTimerComponent extends GameComponent implements Updatable



5. At this point you may want to make any additional components that you may need. For our example all we will need is SimpleTimerComponent.




6. Now we should program the body of our Component(s). For our example, we will include a float time, a getter float getTime() that returns time, and a default constructor.

        {
            private float time;
        
            public float getTime(){
                return time;
            }


7. Next we should implement the methods provided by our interfaces. In our example we are using Updatable which provides us with the 
int update(float frameTime) method. The update method is our way of communicating with our sub-engine. Anything we type in update will be done every frame. We will simply add frameTime to time.

            public int update(float frameTime){
                time += frameTime;
            }
        }


8. Back to our Object, we can now program in the body. In our example we will simply make a default constructor.

        {
            public SimpleTimerObject(){}
        }


9. Now that our object is set up we should give it the Component. For our example, we will add in a reference field to hold the Component and then initiate that field in the constructor. After that we must attach the Component to the Object. This can be done with this.addComponent(Component).

        {
            SimpleTimerComponent component;
        
            public SimpleTimerObject(){
                component = new SimpleTimerComponent();
                this.addComponent(component);
            }


10. Now we need to be able to communicate with the Component. In our example, we can just make a getter, float getComponentsTime(), that will call the components getTime() method.

            public getComponentsTime(){
                return component.getTime();
            }
        }


11. Next, we can add our object to the engine by using World.world.add(Object). It would probably be best to add this in the file com.base.game.TestGame1 somewhere at the bottom. For the example, we will just use 
World.world.add(new SimpleTimerObject())




12. Finally, we can now test our Object to make sure it works. In our example, we can go back to our component and add the line 
System.out.println(“Time: “ + this.getTime()) to the update method and then run the engine to see if it works. If you see Time: # being spammed in chat, it worked!

            public int update(float frameTime){
                time += frameTime;
                System.out.println(“Time: “ + this.getTime());
            }


Congratulations! If you followed along you should now know the basics of how to create your own objects and components for the engine!

**Code:**

*_SimpleTimerObject.java_

    import com.base.engine.core.GameObject;

    public class SimpleTimerObject extends GameObject
    {
        SimpleTimerComponent component;
        
        public SimpleTimerObject(){
            component = new SimpleTimerComponent();
            this.addComponent(component);
        }

        public getComponentsTime(){
            return component.getTime();
        }
    }

*_SimpleTimerComponent.java_

    import com.base.engine.components.GameComponent;
    import com.base.engine.components.attachments.Updatable;

    public class SimpleTimerComponent extends GameComponent implements Updatable
    {
        private float time;
        
        public float getTime(){
            return time;
        }

        public int update(float frameTime){
            time += frameTime;
            System.out.println(“Time: “ + this.getTime());
        }
    }