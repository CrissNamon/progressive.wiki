# GameInitializaer 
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

## Example
````java
import ru.danilarassokhin.progressive.basic.GameInitializer;
public class Main {
    public static void main(String[] args) {
        GameInitializer.init(true);
    }
}
````