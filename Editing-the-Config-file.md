# Redeems Guide

The `config.yml` file is located in `plugins\TwitchRewards` (start the server first for it to appear). Open it with your favorite text editor.

For examples on config files go to the RedeemTemplates folder (it's in the source code). The plugin generates a config file with some redeems by default.

The redeems are formatted as follows:
```
- RedeemTitle
  - Reward: RewardType
  - Parameter1: Value
  - Parameter2: Value
```
`RedeemTitle` must match the reward title on your Twitch channel.

`RewardType` must be selected from the following list of rewards:
* SpawnEntity
* PotionEffect
* Launch
* DropItem
* DropInventory
* GiveItem
* LockInventorySlot
* ClutchChallenge
* GodMode
* Flight
* NoCrafting
* NoBreaking
* NoPlacing
* AddToWhitelist

Some rewards have additional parameters which are explained below along with examples.

# Reward Types

### PotionEffect
Gives a potion effect to the player.

**Parameters:**
* `Effect`: Specifies the type of potion effect to give to the player. It must be set to a value from [PotionEffectType](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html) or `RANDOM`. Examples: `DARKNESS`, `SPEED`, `RANDOM`.
* `Duration`: This parameter specifies the duration of the potion effect in seconds. It must be set to a positive number or `RANDOM`.
* `Amplifier`: This parameter specifies the strength of the potion effect. It must be set to a number between 1-255 or `RANDOM`.

**Example:**
```
- Give me a random potion effect!
    - Reward: PotionEffect
    - Effect: RANDOM
    - Duration: 30
    - Amplifier: 2
```
This would give the player a random potion effect for 30 seconds with an amplifier of 2.

### GiveItem
Gives an item to the player.

**Parameters:**
* `Item`: Specifies the item to give to the player. It must be a valid Material value from [Bukkit Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) or `RANDOM`. Examples: `DIAMOND_SWORD`, `APPLE`, `RANDOM`.

**Example:**
```
- Give me a diamond sword!
   - Reward: GiveItem
   - Item: DIAMOND_SWORD
```
This would give the player a diamond sword when the redeem is used.

### SpawnEntity
Spawns a mob on the player.

**Parameters:**

* `Entity`: Specifies the type of entity to spawn on the player. It must be set to a value from [EntityType](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) or `RANDOM`. Examples: `ZOMBIE`, `CREEPER`, `RANDOM`.
* `Count`: Specifies the number of entities to spawn on the player. It must be set to a positive number or `RANDOM`.

**Example:**
```
- Spawn a random mob on me!
    - Reward: SpawnEntity
    - Entity: RANDOM
    - Count: 3
```
This would spawn 3 random mobs on the player.

### Launch
Launches the player in a random direction.

**Parameters:**

* `Velocity`: Specifies the velocity at which to launch the player. It must be set to a number or `RANDOM`.

**Example:**
```
- Launch me!
    - Reward: Launch
    - Velocity: RANDOM
```
This would launch the player in a random direction with a random velocity.

### DropInventory
Drops the player's entire inventory.

**Example:**
```
- Drop my inventory!
    - Reward: DropInventory
```
This would drop the player's entire inventory.

### LockInventorySlot
Prevents the player from switching their selected hotbar slot for a specified amount of time.

**Parameters:**

* `Time`: Specifies the amount of time in seconds to lock the hotbar slot. It must be set to a positive number or `RANDOM`.

**Example:**
```
- Lock my hotbar slot for 15 seconds
    - Reward: LockInventorySlot
    - Time: 15
```
This would prevent the player from switching their selected hotbar slot for 15 seconds.

### ClutchChallenge
Teleports the player to the sky and makes them clutch with an item.

**Parameters:**

* `ClutchItem`: Specifies the type of item to give to the player to clutch with. It must be set to a value from [Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) or `RANDOM`.
* `Height`: Specifies the height in blocks to teleport the player to the sky. It must be set to a positive number or `RANDOM`.

**Example:**
```
- Make me clutch
    - Reward: ClutchChallenge
    - ClutchItem: RANDOM
    - Height: 100
```
This would teleport the player 100 blocks up and give them a random item to clutch with.

### GodMode
Makes the player invulnerable to damage for a specified amount of time.

**Parameters:**

* `GodModeDuration`: Specifies the amount of time in seconds to make the player invulnerable. It must be set to a positive number or `RANDOM`.

**Example:**
```
- God Mode
    - Reward: GodMode
    - GodModeDuration: 10
```
This would make the player invulnerable for 10 seconds.

### Flight
Makes the player able to fly for a specified amount of time.

**Parameters:**

* `FlightDuration`: Specifies the amount of time in seconds to allow the player to fly. It must be set to a positive number or RANDOM.

**Example:**
```
- Give me flight
    - Reward: Flight
    - FlightDuration: 20
```
This would allow the player to fly for 20 seconds.

### NoCrafting
Makes the player unable to craft for a specified amount of time.

**Parameters:**

* `FlightDuration`: Specifies the amount of time in seconds to make the player unable to craft. It must be set to a positive number or `RANDOM`.

**Example:**
```
- No crafting
    - Reward: NoCrafting
    - NoCraftingDuration: 50
```
This would make the player unable to craft for 50 seconds.

### NoBreaking
Makes the player unable to break blocks for a specified amount of time.

**Parameters:**

* `NoBreakingDuration`: Specifies the amount of time in seconds to make the player unable to break blocks. It must be set to a positive number or `RANDOM`.

**Example:**
```
- No breaking
    - Reward: NoBreaking
    - NoBreakingDuration: 30
```
This would make the player unable to break blocks for 30 seconds.

### NoPlacing
Makes the player unable to place blocks for a specified amount of time.

**Parameters:**

* `NoPlacingDuration`: Specifies the amount of time in seconds to make the player unable to place blocks. It must be set to a positive number or `RANDOM`.

**Example:**
```
- No placing
    - Reward: NoPlacing
    - NoPlacingDuration: 60
```
This would make the player unable to place blocks for 60 seconds.

### AddToWhitelist
Adds the player to the server's whitelist for a specified amount of time. The timer starts counting down the moment they redeem it. They are teleported to the streamer upon joining the server and are given an item that allows them to teleport to the streamer.

**Parameters:**

* `WhitelistDuration`: Specifies the amount of time in seconds to add the player to the server's whitelist. It must be set to a positive number or `RANDOM`.
* `TeleportCooldown`: Specifies the cooldown of the player's teleportation compass. It must be set to a positive number or `RANDOM`.

**Example:**
```
- Add to whitelist
    - Reward: AddToWhitelist
    - WhitelistDuration: 300
    - TeleportCooldown: 60
```
This would add the player to the server's whitelist for 5 minutes, and allow them to teleport to the streamer every minute.