Creating a game using Immortal is simple.

***

First, define a `PlayerGameTracker` to track which game players join and to find them later using `playerGameTracker.getGame(player)`
```java
PlayerGameTracker playerGameTracker = new PlayerGameTracker()
```

Then create a new class extending `Game` to contain your game logic. An example game can be found [here](https://github.com/emortaldev/immortal/blob/main/src/main/java/dev/emortal/immortal/demo/ParkourTagGame.java)
```java
public class ExampleGame extends Game {
    @Override
    public void onStart() {

    }

    @Override
    public void onPlayerLeave(Player player, boolean disconnected) {

    }

    @Override
    public void onEnd() {

    }

    @Override
    public @NotNull Pos pickSpawnPoint(Player player) {
        
    }

    @Override
    public @NotNull Instance createInstance() {
        
    }
}
```

To start your game, instantiate it using the `playerGameTracker` we defined earlier and start it.
```java
Game game = new ExampleGame(playerGameTracker, players);
game.start();
```