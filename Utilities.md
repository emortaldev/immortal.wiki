Immortal provides multiple utilities to aid in developing your games.

---

# Countdowns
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

# 1.8 Knockback
```java
LegacyKnockbackUtil.takeKnockback(source, target);
LegacyKnockbackUtil.takeKnockback(target, position, strength);
LegacyKnockbackUtil.takeKnockback(target, direction, strength);
```