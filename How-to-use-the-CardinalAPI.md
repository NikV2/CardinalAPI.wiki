**First, Let's get the API Instance**

```java
CardinalAPI api = CardinalAPIProvider.getAPI();
```

**Let's try to get the Player's Ping as an example**

```java
api.getPing(player); //Returns an integer of the player's Ping using Reflection
```

**Now, Let's try to use an Event and add a Broadcast message as an example**

```java
@EventHandler
public void onLag(ServerLagEvent e) {
  Bukkit.getServer().broadcastMessage("Oh my god the player is lagging, HELPP!! TPS: " + e.getTPS());
}
```