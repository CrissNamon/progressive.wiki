Here you can find library components explanation

# Story
[Story](https://crissnamon.github.io/progressive/ru/danilarassokhin/progressive/Story.html) is the main component of your game. It contains all characters, locations, quests and nodes.
Any Story implementation should be singleton for correct game activity control.
<br> 
`basic` subpackage contains SimpleStory implementation. You can get your story like:
````java
Story myStory = SimpleStory.getInstance();
````

# StoryStateManager
[StateManager](https://crissnamon.github.io/progressive/ru/danilarassokhin/progressive/Story.html) controls game's states. Same as Story is should be singleton.
<br>
`basic` subpackage contains SimpleStoryStateManager. You can get it like:
````java
StoryStateManager myStoryStateManager = SimpleStoryStateManager.getInstance();
````
To get the current state use [`getCurrentState()`](https://crissnamon.github.io/progressive/ru/danilarassokhin/progressive/managers/StoryStateManager.html#getCurrentState()):
````java
StoryState currentState = myStoryStateManager.getCurrentState();
````
Any game state can have some actions. All actions assigned to some state will be done after become active.
<br>
You can assign actions to states like:
````java
//Actions have parameters with some cool stuff!
simpleStoryStateManager.addAction(StoryState.NODE_TRANSITION_START, (oldNode) -> System.out.println("Node transition start"));
//You can specify action param type...
simpleStoryStateManager.<SimpleStoryNode>addAction(StoryState.NODE_TRANSITION_END, (newNode) -> System.out.println("Node transition end"));
simpleStoryStateManager.addAction(StoryState.LOCATION_MOVE_COMPLETE, (newLocation) -> {
     //...or get an Object by default
     //You can try-with-resource (yup, some types are AutoClosable)
     try(SimpleStoryLocation l = (SimpleStoryLocation) newLocation) {
         System.out.println("MOVE TO LOCATION " + l.getName() + " complete");
     }catch (Exception e) {
         System.out.println("NOT A LOCATION!");
     }
     //...or you can use THE OBJECT CASTER
     SimpleObjectCaster simpleObjectCaster = new SimpleObjectCaster();
     //cast will return casted object and make action, you had specified!
     SimpleStoryLocation castedLocation = simpleObjectCaster.cast(newLocation, SimpleStoryLocation.class, (l) -> System.out.println("MOVE TO LOCATION " + l.getName() + " complete"));
});
````
All available states are in [`StoryState`](https://crissnamon.github.io/progressive/ru/danilarassokhin/progressive/data/StoryState.html) enum