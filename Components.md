Here you can find framework components explanation for version 0.1.3

## GameInitializer 
[`GameInitializer`](https://github.com/CrissNamon/progressive/blob/main/src/main/java/ru/danilarassokhin/progressive/basic/GameInitializer.java)
initiates core components of framework such as Game IoC and DI
___
- static init(String[] args)
    * Gets command line args and initiates [`BasicGame`](https://github.com/CrissNamon/progressive/blob/main/src/main/java/ru/danilarassokhin/progressive/basic/BasicGame.java) and [`BasicDIContainer`](https://github.com/CrissNamon/progressive/blob/main/src/main/java/ru/danilarassokhin/progressive/basic/BasicDIContainer.java)
### Usage
````java
import ru.danilarassokhin.progressive.basic.GameInitializer;

public class Main {

    public static void main(String[] args) {
        //Initiate game components such as DI container and Game
        GameInitializer.init(args);
    }
}
````

## Game IoC
Game is an IoC container which stores all of your game objects and provides their synchronized work. 
___
### Game settings
* Frame time
    * Interval in ms with which Game will send `update` message to `GlobalPublisher`. Be careful, it's an ideal frame time. In real this time will vary in some limits. For example if you set frame time to 16 ms, in work it will vary from 14 to 20. Your game scripts will also affect this time if they have some complicated logic. So the first rule: do not put complicated logic in update method! It should be used to update just some parameters of game scripts, character movement for example
* Static
    * If true, then game won't automatically send `update` message, but you do
* Frame time type
    * SEQUENCE means that subscribers in `GlobalPublisher` will receive messages in order they were subscribed one by other
    * PARALLEL means that parallel stream will be used to send messages to subscribers without order guarantee
* GameObjectClass
    * Class that will be used to create game objects. Can be set only ones
___
### Game methods
* addGameObject()
    * Creates new empty `GameObject` and returns it
* removeGameObjects(GameObject o)
    * Removes game object from Game and calls dispose() on object
* start()
    * Starts your game
* update(delta)
    * Calls global update manually
    * delta is a time passed since last update in ms. You should make some important things, such as movement, to rely on this time
* stop()
    * Stops a game
<p align="center">
<img src="https://github.com/CrissNamon/progressive/blob/main/Progressive%20lifecycle.png">
</p>

### Example of game creation

````java
//Get game instance
BasicGame game = BasicGame.getInstance();
//Set GameObject class
game.setGameObjectClass(BasicGameObject.class);
//Set frame time (16 ms ~ 60fps)
game.setFrameTime(16);
//Define is your game is static
game.setStatic(false);
//Set frame time
game.setFrameTimeType(GameFrameTimeType.PARALLEL);

//Add game object and attach some script to it
GameObject myObject = game.addGameObject();
EchoSystem myObjEchoSystem = myObj.getGameScript(EchoSystem.class);

//Start your game
game.start();
````


## Dependency injection
DI container is a magic thing that can create objects called "beans" from classes or methods. Created beans will be stored in DI container and you can get them any time by their name or class. You can also use annotations to auto inject beans in some fields or methods when you create some other object, doesn't matter is they are beans or just regular classes.
___
### DI container methods
* getBean(String name, Class class)
    * Gets bean by it's name and class or throws RuntimeException if bean doesn't exists
* getBean(Class class)
    * Gets random bean of given class or throws RuntimeException if no beans with given class are exist
* tryGetBean(String name, Class class)
    * Tries to get bean by it's name and class or throws BeanNotFoundException
* tryGetBean(Class class)
    * Tries to get random bean of given class or throws BeanNotFoundException
* loadConfiguration(Class extends AbstractConfiguration)
    * Loads configuration class
    * Configuration class may contain annotations ComponentScan(String[]) to provide packages with GameBean classes, Components(Class[]) to provide specific GameBean classes and methods annotated as GameBean
* static create(Class, Object... args)
   * Creates new instance of Class with given args and makes auto injection

### Examples of DI usage
Start using DI container with creating configuration class:
````java
//Configuration class must extends AbstractConfiguration
public class BasicConfiguration extends AbstractConfiguration {

}
````
To load this configuration into DI container use `loadConfiguration`
````java
BasicDIContainer.getInstance().loadConfiguration(BasicConfiguration.class);
````
Sometimes DI container can't scan packages for classes you point to with `@ComponentScan`. Then you can use your own `PackageLoader`:
````java
//PackageLoader gives you name of package and awaits you to return Set<Class> - set of classes to load as beans or configurations
BasicDIContainer.getInstance().loadConfiguration(BasicConfiguration.class, (name) -> { 
    return new HashSet<>();
});
````
### Game beans
You can create beans from classes and methods with `@GameBean`. This annotation has some properties you need to know about:
* <p>name - specifies bean name. If not specified, then bean will get method or class name in lower case</p>
* <p>policy - bean creation policy. Default singleton - create once and always reuse it, object - create bean only on getBean call
* <p>qualifiers - used in bean creation from method. Specifies params to auto inject as method args. If all qualifiers for all parameters are specified, then searches for beans with given names and types. Otherwise searches for any beans of given types. Invokes method after injection and makes bean of method's return type</p>
* <p>strict - specifies if DI container should try to search for bean with any name or create it from args type or throw a RuntimeException otherwise</p>
* <p>order - specifies order in which annotated methods will be executed</p>

### Bean creation strategy

#### Bean creating strategy from methods
<p>Sort methods in class by parameters count, then tries to search existed beans to inject in parameters or tries to create them if strict = false.</p>

#### Bean creating strategy from classes
<p>Tries to create new instance of class. If constructor has parameters then tries to search for existing beans or tries to create them if strict = false</p>

### Beans examples


````java
//Will scan package "ru.danilarassokhin.progressive.basic.configuration" for classes with @GameBean annotation
@ComponentScan("ru.danilarassokhin.progressive.basic.configuration")
//Will try to create bean from BasicObjectCaster class
@Components(BasicObjectCaster.class)
public class BasicConfiguration extends AbstractConfiguration {

    private long globalIdGenerator = -1;

    //Will create bean of type BasicObjectCaster and name "objCaster"
    @GameBean(name = "objCaster")
    public BasicObjectCaster objCaster() {
        return new BasicObjectCaster();
    }

    //Will add bean information of type Long and name "globalIdGenerator". 
    //Will create new object every time when you call getBean
    //Will give new Long value every time you call getBean("globalIdGenerator", Long.class)
    @GameBean(name = "globalIdGenerator", policy = GameBeanCreationPolicy.OBJECT)
    public Long generateId() {
        return ++globalIdGenerator;
    }

    //Will create bean with type GameItem and name "createitem"
    //Before method call will inject random bean of type Long as parameter if such bean exists
    @GameBean
    public GameItem createItem(Long id) {
        GameItem item = new GameItem();
        item.setId(id);
        return item;
    }

}
````

To create bean from class:
````java
//Will create bean with name objCaster
@GameBean(name = "objCaster")
public final class BasicObjectCaster implements GameObjectCaster {
}
````
After beans loading you can get them:
````java
//Get bean with name "objCaster" of type BasicObjectCaster
BasicObjectCaster basicObjectCaster = BasicDIContainer.getInstance().getBean("objCaster", BasicObjectCaster.class);
//Get first bean of type GameItem
GameItem gameItem = BasicDIContainer.getInstance().getBean(GameItem.class);
````
If bean doesn't exists then `getBean` will throw RuntimeException. If you want to catch exceptions use tryGetBean instead

### Auto injection of beans

## StateManager
___

## GameObject
___

## GameScript
___

## Publisher
___

## Proxy classes and objects
___

## GameLogger
___
