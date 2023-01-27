# Game IoC
Game is an IoC container which stores all of your game objects and provides their synchronized work. 

## Game settings
* Frame time
    * Interval in ms with which Game will call `update` in each `GameObject`. Be careful, it's an ideal frame time. In real this time will vary in some limits. For example if you set frame time to 16 ms, in work it will vary from 14 to 20. Your game scripts will also affect this time if they have some complicated logic. So the first rule: do not put complicated logic in update method! It should be used to update just some parameters of game scripts, character movement for example
* Static
    * If true, then game won't automatically send `update` message, but you do
* GameObjectClass
    * Class that will be used to create game objects. Can be set only ones

## Game methods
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
## Game lifecycle
<p align="center">
<img src="https://github.com/CrissNamon/progressive/blob/main/Progressive%20lifecycle.png">
</p>

## Example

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

//Add game object and attach some script to it
GameObject myObject = game.addGameObject();
EchoSystem myObjEchoSystem = myObj.getGameScript(EchoSystem.class);

//Start your game
game.start();
````