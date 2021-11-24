Here you can find framework components explanation

## BasicComponentManager
Component manager stores all core systems of Progressive: Game, DIContainer, Logger, ProxyCreator and provides global access to them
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

- static init(boolean autoScan)
    * initiates `BasicGame`, `BasicDIContainer`
    * if autoScan is true, then tells `BasicDIContainer` to scan all available packages for configuration and game beans
- static init(PackageScanner, PackageLoader, autoScan)
    * same as previous, but scans packages with custom `PackageScanner` and `PackageLoader`

`GameInitializer.init(true)` replaces such code
````java
DIContainer diContainer = new BasicDIContainer();
BasicComponentManager.setDiContainer(diContainer);
Game game = new BasicGame();
BasicComponentManager.setGame(game);
diContainer.init();
````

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

### Game settings
* Frame time
    * Interval in ms with which Game will call `update` in each `GameObject`. Be careful, it's an ideal frame time. In real this time will vary in some limits. For example if you set frame time to 16 ms, in work it will vary from 14 to 20. Your game scripts will also affect this time if they have some complicated logic. So the first rule: do not put complicated logic in update method! It should be used to update just some parameters of game scripts, character movement for example
* Static
    * If true, then game won't automatically send `update` message, but you do
* GameObjectClass
    * Class that will be used to create game objects. Can be set only ones
___
### Game methods
* setPreStart(GameAction)
    * Sets action which will be called before game start
* setPostStart(GameAction)
    * Sets action which will be called after game start and before first update call
* setPreUpdate(GameAction)
    * Sets action which will be called before each update call
* setPostUpdate(GameAction)
    * Sets action which will be called after each update call
* addGameObject()
    * Creates new empty `GameObject` and returns it
* removeGameObject(GameObject o)
    * Removes game object from Game and calls dispose() on object
* start()
    * Starts your game
* update(delta)
    * Calls global update manually
    * delta is a time passed since last update in ms. You should make some important things, such as movement, to rely on this time
* stop()
    * Stops a game
### Game lifecycle
<p align="center">
<img src="https://github.com/CrissNamon/progressive/blob/main/Progressive%20lifecycle.png">
</p>

### Example of game creation

````java
//Get game instance
BasicGame game = BasicComponentManager.getGame();
//or create your own instance...
game = new BasicGame();
BasicComponentManager.setGame(game);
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
* <p>variant - specifies variant this bean will be used in. Only beans with variant, which equals to variant specified in BasicDIContainer will be loaded. You can create beans for different use cases, build platforms, etc.</p>

#### Bean variants
You can specify variant in `BasicDIContainer` constructor. `@GameBean` has two constants:
* DEFAULT_VARIANT - default variant used in empty `BasicDIContainer` constructor
* GLOBAL_VARIANT - default variant used in `@GameBean`. Beans with GLOBAL_VARIANT will be loaded anyway
````java
//Create DI container with default variant
BasicDIContainer defaultContainer = new BasicDIContainer();
//Create DI container with Android variant
BasicDIContainer diContainer = new BasicDIContainer("Android");
````
To specify variant in game bean use `variant` parameter
````java
public interface ItemVariant {
  String getVariant();
}

//Will be load if DI container variant is set to Android
@GameBean(variant = "Android")
public class AndroidVariant implements ItemVariant {
  @Override
  public String getVariant() {
    return "Android";
  }
}

//Will be loaded anyway, cause default variant is GameBean.GLOBAL_VARIANT
@GameBean
public class WindowsVariant implements ItemVariant {
  @Override
  public String getVariant() {
    return "Windows";
  }
}
````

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
    
    //Will inject beans of type MyService, MyServiceB into constructor parameters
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

### Post creation methods
If you want to invoke some method after constructor, create methods with no parameters and annotate it with `@Autofill`
````java
public class MyClass {
    @Autofill
    public void afterCreation() {
      System.out.println("I've been created!")
    }
}
````

## StateManager
StateManager contains information about current game state. You can subscribe to state changes to listen your game flow changes.

### Create state manager
Progressive has basic implementation called `BasicGameStateManager`
````java
//Create state manager instance
BasicGameStateManager stateManager = new BasicGameStateManager();
````
You can define state manager in `Game` constructor
````java
//Create game instance with state manager
Game game = new BasicGame(stateManager);
//Put game instance to component manager for global access
BasicComponentManager.setGame(game);
````

### Listen for state changes
You can add listener for some state with `addListener` method. On state change `GameStateManager` will send message for all listeners with some payload. Available payloads of `BasicGame` you can find at [lifecycle scheme](#game-lifecycle)

````java
//Subscribe to some state. This will be executed when game will be initialized first time
//Listener will receive current game instance as payload
stateManager.<BasicGame>addListener(GameState.INIT, (g) -> BasicComponentManager
    .getGameLogger().info("GAME INITIATED\n"));
````

## GameObject
`GameObject` is an interface represents game object - abstract container with some scripts. Each game object uses single responsibility principle. For example GameObject called character should contains scripts for character creation and etc.
Basic implementation of `GameObject` called `BasicGameObject` where every object has it's own unique id.
### Game object creation
````java
//Create new game object
GameObject myObj = game.addGameObject();
//Get object id
Long myObjId = myObj.getId();
//Removes object from game and calls dispose() on it
game.removeGameObject(myObj);
````
### Attaching scripts
Every script in each game object is unique. It means, that game object may have only one script instance of some type. 
````java
//Attach new script of type EchoSystem or get already attached script
EchoSystem echoSystem = myObj.getGameScript(EchoSystem.class);

GameItem gameItem = diContainer.getBean("simpleGameItem", GameItem.class);
//Attach new script of type GameItemSystem and use gameItem object in GameItemSystem class constructor
GameItemSystem itemSystem = myObj.getGameScript(GameItemSystem.class, gameItem);

//Check if script of given type is attached
boolean hasItemSystem = myObj.hasGameScript(GameItemSystem.class);
//Get all scripts attached to this object
Set<GameScript> allScripts = myObj.getGameScripts();
//Detaches script from game object
myObj.removeGameScript(GameItemSystem.class);
````

### Updating GameObject
`GameObject` has method called `update`, which invokes `update` on each `GameScript` attached to this object. This method will be called automatically on each `GameObject` after calling `update` in `Game`.

### Disposing objects
Every `GameObject` has `dispose()` method. It contains logic for game object disposing. In `BasicGameObject` it removes all game scripts for given object. `dispose()` will be called automatically on game.removeGameObject(object)
````java
//Dispose object manually
myObj.dispose();
//Remove object from game and dispose() it
game.removeGameObject(myObj);
````

## GameScript
[`GameObject`](https://github.com/CrissNamon/progressive/wiki/Components#gameobject) is a container for `GameScript`. But what is `GameScript`? Game script - module implementing some logic. It can be character system, inventory system or anything else.
### Updating script
`GameScript` has method called `update`. This method will be called automatically on each `GameScript` after calling `update` in `GameObject`.
### Creating game scripts
Every game script class need to implement `GameScript` interface and must be annotated with `@IsGameScript`
````java
//Simple Echo script
@IsGameScript
public class EchoSystem implements GameScript {

  //Parent GameObject this script will be attached to
  private GameObject parent;

  @Override
  public GameObject gameObject() {
    return parent;
  }

  @Override
  //Will be injected with parent game object while script instance creation
  public void setGameObject(GameObject parent) {
    this.parent = parent;
  }

  @Override
  public void update(long delta) {
    say(delta);
  }

  //This will be called on global game update
  private void say(Object message) {
    System.out.println(message);
  }
}
````
### Script dependencies
Some script may depend on other scripts.
You can specify dependencies in `@RequiredGameScript` annotation. This annotation already includes `@IsGameScript`, so you don't need to specify it implicitly. Required scripts will be attached to game object after this script creation.
````java
//Simple Echo script
//Requires GameItemSystem script
@RequiredGameScript(GameItemSystem.class)
public class EchoSystem implements GameScript {

  //Parent GameObject this script will be attached to
  private GameObject parent;

  @Override
  public GameObject gameObject() {
    return parent;
  }

  @Override
  //Will be injected with parent game object while script instance creation
  public void setGameObject(GameObject parent) {
    this.parent = parent;
  }

  @Override
  public void update(long delta) {
    say(delta);
  }

  //This will be called on global game update
  private void say(Object message) {
    System.out.println(message);
  }
}
````

### Script injection
To get dependencies from parent game object you can use `@FromParent` annotation on script fields. Fields will be injected with game scripts after this script creation. If there is no scripts exist of given type they will be created and attached to parent game object.
````java
//Simple Echo script
//Requires GameItemSystem script
@RequiredGameScript(GameItemSystem.class)
public class EchoSystem implements GameScript {

  //Will inject GameItemSystem from parent GameObject
  @FromParent
  private GameItemSystem gameItemSystem;

  //Parent GameObject this script will be attached to
  private GameObject parent;

  @Override
  public GameObject gameObject() {
    return parent;
  }

  @Override
  //Will be injected with parent game object while script instance creation
  public void setGameObject(GameObject parent) {
    this.parent = parent;
  }

  @Override
  public void update(long delta) {
    say(delta);
  }

  //This will be called on global game update
  private void say(Object message) {
    System.out.println(message);
  }
}
````
So, if you need dependent script to use it in other script, you can use `@FromParent` without `@RequiredGameScripts`. If you need dependencies which won't be used in this script, you can use only `@RequiredGameScripts`.

## Publisher
Under construction...

## Proxy classes and objects
In short, a proxy is a wrapper or agent object that is being called by the client to access the real serving object behind the scenes.

### ProxyCreator
`ProxyCreator` is an interface which defines behavior of proxy creation mechanism in Progressive. It has basic implementation called `BasicProxyCreator` which uses ByteBuddy for proxy creation. ProxyCreator can create both proxy classes and proxy objects from their originals, which can intercept method calls from originals.

#### MethodInterceptor
`MethodInterceptor` defines interceptor behavior for method interception. It has only one method `intercept`:
- returns `Object` - result of method call
- it accepts original method, proxy method, proxy object from which method was called and parameters with which method was called

#### Proxy classes
`ProxyCreator` can create proxy classes from some basic classes.
Under construction...

## GameLogger
`GameLogger` interface represents some abstract game logger. Basic implementation of GameLogger called SimpleGameLogger and uses `System.out` to print messages.
### Usage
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
### Color constants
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