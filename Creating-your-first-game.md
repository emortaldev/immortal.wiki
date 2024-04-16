Creating a game using Immortal is simple.

***

# The Basics

First, define a `PlayerGameTracker` to track which game players join and to find them later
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
Just remember, when listening to events, make sure to use `getEventNode()` instead of the global event handler. This means you only listen to events caused inside of that one game's world.
You may also want to use the scheduler on objects like an instance, entity or player with `instance.scheduler()`, `entity.scheduler()` as this means tasks added to them will automatically be cancelled once the game ends or the entity/player is removed.

To start your game, instantiate it using the `playerGameTracker` we defined earlier and start it.
```java
Game game = new ExampleGame(playerGameTracker, players);
game.start();
```

If you want to find out what game a player is in, simply ask the PlayerGameTracker!
```java
playerGameTracker.getGame(player);
```

# Creating a lobby
Now that you know how to create a game and start it, you may want to have a lobby to contain players before a game starts.

Immortal provides utilities to make this easier

...

# Matchmaking
You've got your game and your lobby, but now you want to run multiple games simultaneously.

Immortal can handle this for you

...