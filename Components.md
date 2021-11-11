Here you can find framework components explanation

## BasicComponentManager
Component manager stores all core systems of Progressive: Game, DIContainer, Logger, ProxyCreator
````java
//Sets DI container instance to BasicComponentManager
BasicComponentManager.setDiContainer(myDiContainerObj);
//Gets current DI container of use BasicDIContainer
DIContainer diContainer = BasicComponentManager.getDiContainer();

//Sets game instance to BasicComponentManager
BasicComponentManager.setGame(myGameObj);
//Gets current game instance or use BasicGame
Game game = BasicComponentManager.getGame();

//Sets proxy creator instance to BasicComponentManager
BasicComponentManager.setProxyCreator(myProxyCreatorObj);
//Gets current proxy creator or use BasicProxyCreator
ProxyCreator proxyCreator = BasicComponentManager.getProxyCreator();

//Sets game logger instance to BasicComponentManager
BasicComponentManager.setGameLogger(myGameLoggerObj);
//Gets current game logger or use SimpleGameLogger
GameLogger gameLogger = BasicComponentManager.getGameLogger();
````

## GameInitializer 
[`GameInitializer`](https://github.com/CrissNamon/progressive/blob/main/src/main/java/ru/danilarassokhin/progressive/basic/GameInitializer.java)
initiates core components of framework such as Game IoC and DI
___
- static init(boolean autoScan)
    * initiates `BasicGame`, `BasicDIContainer`
    * if autoScan is true, then tells `BasicDIContainer` to scan all available packages for configuration and game beans
- static init(PackageScanner, PackageLoader, autoScan)
    * same as previous, but scans packages with custom `PackageScanner` and `PackageLoader`

### Usage
````java
import ru.danilarassokhin.progressive.basic.GameInitializer;
public class Main {
    public static void main(String[] args) {
        GameInitializer.init(true);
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
    * SEQUENCE means All scripts will be notified in sequence they were subscribed
    * PARALLEL means GlobalPublisher will try to notify scripts using parallel unordered streams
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
* getBean(String, Class)
    * Gets bean by it's name and class or throws BeanNotFoundException if bean doesn't exists
* getBean(Class)
    * Gets bean of given class. 
    * Throws BeanNotFoundException if no beans with given class are exist
    * Throws BeanConflictException if there more than one bean of given class exists
* searchBean(String, Class)
    * Searches for bean by it's name and class and returns Optional
* searchBean(Class)
    * Searches for bean of given class and returns Optional
* loadConfiguration(Class)
    * Loads configuration class
    * Configuration class must be annotated as `@Configuration`
    * Configuration class may contain annotations `@ComponentScan(String[])` to provide packages with GameBean classes, `@Components(Class[])` to provide specific GameBean classes and methods annotated as GameBean
* loadBean(Class)
    * Loads class annotated as `@GameBean` into DI container

### Examples of DI usage
Start using DI container with creating configuration class:
````java
//Configuration class must be annotated as @Configuration
@Configuration
public class BasicConfiguration {

}
````
To load this configuration into DI container use `loadConfiguration`
````java
BasicComponentManager.getDiContainer().loadConfiguration(BasicConfiguration.class);
````
Sometimes DI container can't scan packages for classes you point to with `@ComponentScan`. Then you can use `@Components`:
````java
@Configuration
@Components({MyBeanA.class, MyBeanB.class})
public class BasicConfiguration {

}
````
### Game beans
You can create beans from classes and methods with `@GameBean`. This annotation has some properties you need to know about:
* <p>name - specifies bean name. If not specified, then bean will get method or class name in lower case</p>
* <p>policy - bean creation policy. Default singleton - create once and always reuse it, object - create bean only on getBean call
* <p>order - specifies order in which annotated methods in configuration will be executed</p>

### Bean creation strategy

#### Bean creating strategy from methods
<p>Sort methods in class by parameters count, then sorts method by order() in `@GameBean` then tries to search existed beans to inject in parameters. Configuration classes are bean providers. DIContainer loads them unordered, so methods in configuration class shouldn't rely on methods from other configuration classes or game bean classes.</p>

#### Bean creating strategy from classes
<p>Tries to create new instance of class. If class has a constructor annotated with `@Autofill` has parameters then tries to search for existing beans </p>

### Bean examples

````java
//Configuration class must be annotated as @Configuration
@Configuration
//Will scan ru.danilarassokhin.example.component package for @GameBean classes and @Configuration classes
@ComponentScan("ru.danilarassokhin.example.component")
@Components({GameItem.class})
public class BasicConfiguration {

  private long globalIdGenerator = -1;

  //Will create bean of type BasicObjectCaster and name "objCaster"
  @GameBean(name = "objCaster")
  public BasicObjectCaster objCaster() {
    return new BasicObjectCaster();
  }

  //Will add bean information of type Long and name "globalIdGenerator".
  //Will create new object every time when you call getBean
  //Will give new Long value every time you call getBean("globalIdGenerator", Long.class)
  @GameBean(name = "globalIdGenerator", policy = GameBeanCreationPolicy.OBJECT, order = 1)
  public Long generateId() {
    return ++globalIdGenerator;
  }

  //Will create bean with type GameItem and name "createitem"
  //Before method call will inject random bean of type Long as parameter if such bean exists
  @GameBean(policy = GameBeanCreationPolicy.OBJECT, order = 2)
  public GameItem createItem(@Qualifier("globalIdGenerator") Long id) {
    GameItem item = new GameItem();
    item.setId(id);
    return item;
  }

  //Use @Qualifier to specify bean name to inject
  @GameBean(name = "generate", order = 3)
  public Long generate(@Qualifier("globalIdGenerator") Long id) {
    return ++globalIdGenerator;
  }

  //Will create bean with type GameItem and name "gameItem"
  //Will inject bean with name "globalIdGenerator" as Long arg
  @GameBean(name = "gameItem", policy = GameBeanCreationPolicy.OBJECT, order = 4)
  public GameItem createItemWithIdGenerator(@Qualifier("generate") Long id) {
    return createItem(id);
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
//Get bean by it's name and class
BasicObjectCaster basicObjectCaster = diContainer.getBean("objCaster", BasicObjectCaster.class);
//There is only one bean of type BasicObjectCaster, so bean name is not required
basicObjectCaster = diContainer.getBean(BasicObjectCaster.class);
//Get bean as interface
GameComponent simpleGameItem = diContainer.getBean("simpleGameItem", GameComponent.class);
````
If bean doesn't exists then `getBean` will throw BeanNotFoundException.

### Auto injection of beans
Beans from DI container can be injected in class fields, constructor and method parameters. There two ways to inject beans:
* implicit, while other bean creation
* explicit, through `BasicComponentCreator`

Both ways have a common part. Element must be annotated with `@Autofill`
````java
public interface MyService {}

@GameBean(name = "MyServiceA")
public class MyServiceA implements MyService {}

@GameBean(name = "MyServiceB")
public class MyServiceB implements MyService {}

public class MyClass {
    //Will inject bean of type MyService with name myservice
    @Autofill
    private MyService myService;
    
    //Will inject beans of type MyClassC, MyClassD into constructor parameters
    @Autofill
    public MyClass(MyService myServiceA, MyServiceB myServiceB) {}
}
````
In example above beans will be injected into class field and constructor parameters. But in example above `BeanConflictException` will be thrown. That is because field and constructor of class `MyClass` requires parameter of type MyService, but there are more than one bean of type MyService exist: `MyServiceA` and `MyServiceB`. In such a situation you need to specify name of bean you want to inject with `@Qualifier` annotation. So, `MyClass` above should be changed to:
````java
public class MyClass {
    //Will inject bean of type MyService with name MyServiceA
    @Autofill
    @Qualifier("MyServiceA")
    private MyService myService;
    
    //Will inject beans of type MyService with name MyServiceA, MyServiceB into constructor parameters
    @Autofill
    public MyClass(@Qualifier("MyServiceA") MyService myServiceA, MyServiceB myServiceB) {}
}
````

Now you have two ways to create object and inject beans into it
#### GameBean way
Make MyClass game bean and put it into DI container:
````java
@GameBean
public class MyClass {
    //Will inject bean of type MyService with name MyServiceA
    @Autofill
    @Qualifier("MyServiceA")
    private MyService myService;
    
    //Will inject beans of type MyService with name MyServiceA, MyServiceB into constructor parameters
    @Autofill
    public MyClass(@Qualifier("MyServiceA") MyService myServiceA, MyServiceB myServiceB) {}
}

//Load bean into container
diContainer.loadBean(MyClass.class);
````

#### BasicComponentCreator way
Use `BasicComponentCreator` to create object of any class:
````java
MyClass myClassObj = BasicComponentCreator.create(MyClass.class);
````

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
`GameLogger` interface represents some abstract game logger. Basic implementation of GameLogger called SimpleGameLogger and uses `System.in` to print messages.
````java
//Get current game logger or use SimpleGameLogger
GameLogger simpleLogger = BasicComponentManager.getGameLogger();

//Log some message with "MyAppPrefix" prefix
simpleLogger.log("MyAppPrefix", "MyMessage");
//Log some information
simpleLogger.info("My information");
//Log some warning
simpleLogger.warning("My warning");
//Log some error
simpleLogger.error("My error");
````
GameLogger interface contains some color code constants:
````java
String RESET = "\033[0m";  // Text Reset
String BLACK = "\033[0;30m";   // BLACK
String RED = "\033[0;31m";     // RED
String GREEN = "\033[0;32m";   // GREEN
String YELLOW = "\033[0;33m";  // YELLOW
String BLUE = "\033[0;34m";    // BLUE
String PURPLE = "\033[0;35m";  // PURPLE
String CYAN = "\033[0;36m";    // CYAN
String WHITE = "\033[0;37m";   // WHITE
````