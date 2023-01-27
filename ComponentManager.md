# BasicComponentManager
Component manager stores all core systems of Progressive: Game, DIContainer, Logger, ProxyCreator and provides global access to them

## Example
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