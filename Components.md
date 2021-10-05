Here you can find framework components explanation

# Game 
Game is an IoC container which stores all of your game objects. Game has some settings you can change:
* Frame time
    * Interval in ms with which Game will send `update` message to `GlobalPublisher`. Be careful, it's an ideal frame time. In real this time will vary in some limits. For example if you set frame time to 16 ms, in work it will vary from 14 to 20. Your game scripts will also affect this time if they have some complicated logic. So the first rule: do not put complicated logic in update method! It should be used to update just some parameters of game scripts, character movement for example
* Static
    * If true, then game won't automatically send `update` message, but you do
* Frame time type
    * SEQUENCE means that subscribers in `GlobalPublisher` will receive messages in order they were subscribed one by other
    * PARALLEL means that parallel stream will be used to send messages to subscribers without order guarantee
* GameObjectClass
    * Class that will be used to create game objects. Can be set only ones

<br>Game methods:
* addGameObject()
    * Creates new empty `GameObject` and returns it
* start()
    * Starts your game
* update(delta)
    * Calls global update manually
    * delta is a time passed since last update in ms. You should make some important things, such as movement, to rely on this time

<br>Example of game creation:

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


# Dependency injection container
DI container is a magic thing that can create objects called "beans" from classes or methods. Created beans will be stored in DI container and you can get them any time by their name or class. You can also use annotations to auto inject beans in some fields or methods when you create some other object, doesn't matter is they are beans or just regular classes.

<br>Methods:
