Creating a game using Immortal is simple.

***

# The Basics

First, define a `PlayerGameTracker` to track which game players join and to find them later
```java
Tracker tracker = new PlayerGameTracker()
```

Then create a new class extending `Game` to contain your game logic. An example game can be found [here](https://github.com/emortaldev/immortal/blob/main/src/main/java/dev/emortal/immortal/demo/ParkourTagGame.java)
```java
public class ExampleGame extends Game {
    @Override
    public void onStart() {

    }

    @Override
    public void onPlayerJoin(Player player) {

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

To start your game, instantiate it using the tracker we defined earlier and start it.
```java
Game game = new ExampleGame(tracker, players);
game.start();
```

If you want to find out what game a player is in, simply ask the tracker!
```java
tracker.getGame(player);
```

If you want to get a list of games that are running
```java
tracker.getGames()
tracker.getGames(ExampleGame.class) // Only ExampleGames
```

# Creating a lobby
Now that you know how to create a game and start it, you may want to have a lobby to contain players before a game starts.

## Countdowns
Immortal provides utilities to make creating countdowns easier
```java
// Create a countdown that is 5 seconds long
Task countdownTask = Countdown.startCountdown(5, (num) -> {
  // Code to run every second of the countdown
  player.sendMessage(Component.text("Game starting in " + num + " seconds!"));
}, () -> {
  // Code to run once the countdown has finished
  Game game = new ExampleGame(tracker, players);
  game.start();
});
```