# Overview

The `config.yml` file is located in `plugins\TwitchRewards` (start the server first for it to appear). Open it with your favorite text editor.

This file is what lets you customize redeems and some additional settings that you cannot do with commands.
Note that for changes you make to take effect you must save the file and **restart** the server.

This article is split into 3 things you can customize:
* [Redeem Sound](https://github.com/Gameoholic/TwitchRewards/wiki/Editing-the-Config-file#redeem-sound) `(optional)`
* [Redeem Messages](https://github.com/Gameoholic/TwitchRewards/wiki/Editing-the-Config-file#redeem-messages) `(optional)`
* [Redeems Customization](https://github.com/Gameoholic/TwitchRewards/wiki/Editing-the-Config-file#redeems-customization)

# Redeem Sound
To change the sound that plays when a redeem goes through, change the value of `Sound` to a sound from [this list](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html).

By default, it's `Sound: BLOCK_GLASS_BREAK `

# Redeem Messages
To change the message that gets sent when a redeem goes through, change the value of `RedeemMessage`.

To use color codes, insert an `&` along with a [Minecraft Color Code](https://www.digminecraft.com/lists/color_list_pc.php). For example, doing `&e` will change the color to yellow.

There are some arguments you can use:
* STREAMER_USERNAME: The Twitch username of the streamer
* ACTIVATOR_USERNAME: The Twitch username of the user who redeemed the redeem
* REDEEM_TITLE: The title of the redeem
* POINTS: The amount of channel points the redeem costed
* MESSAGE: The message that the user provided with the redeem. Will be formatted like this: "Message here". In case a message wasn't provided, it'll be blank.

Recommended value for if you're streaming alone: 

`"&eACTIVATOR_USERNAME activated &bREDEEM_TITLE &efor POINTS points. MESSAGE"`

Recommended value for multiple streamers: 

`"&aSTREAMER_USERNAME: &eACTIVATOR_USERNAME activated &bREDEEM_TITLE &efor POINTS points. MESSAGE"` (default)

This is how the default option looks on Minecraft:
![image](https://user-images.githubusercontent.com/30177004/234110246-37e6ddee-2dc6-4f9a-b26d-25e4ea35cb2a.png)


# Redeems Customization
For redeem examples go to the [RedeemTemplates](https://github.com/Gameoholic/TwitchRewards/tree/main/RedeemTemplates) folder. The plugin generates a config file with some redeems and settings by default.

The redeems are formatted as follows:
```yml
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
* RemoveItem
* DropInventory
* GiveItem
* LockInventorySlot
* ClutchChallenge
* GodMode
* Invincibility
* Flight
* NoCrafting
* NoBreaking
* NoPlacing
* AddToWhitelist
* AirDrop
* TNTRun

Most rewards have additional parameters which are explained below along with examples.

# Reward Types

### PotionEffect
Gives a potion effect to the player.

**Parameters:**
* `Effect`: Specifies the type of potion effect to give to the player. It must be set to a value from [PotionEffectType](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html) or `RANDOM`. Examples: `DARKNESS`, `SPEED`, `RANDOM`.
* `Duration`: This parameter specifies the duration of the potion effect in seconds. It must be set to a positive number or `RANDOM`.
* `Amplifier`: This parameter specifies the strength of the potion effect. It must be set to a number between 1-255 or `RANDOM`.

**Example:**
```yml
- Give me a random potion effect!:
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
```yml
- Give me a diamond sword!:
   - Reward: GiveItem
   - Item: DIAMOND_SWORD
```
This would give the player a diamond sword when the redeem is used.

### SpawnEntity
Spawns a mob on the player.

**Parameters:**

* `Entity`: Specifies the type of entity to spawn on the player. It must be set to a value from [EntityType](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html), `RANDOM` `RANDOM_GOOD` or `RANDOM_BAD`. Examples: `ZOMBIE`, `CREEPER`, `RANDOM`.
* `Count`: Specifies the number of entities to spawn on the player. It must be set to a positive number or `RANDOM`.

**Example:**
```yml
- Spawn a random mob on me!:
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
```yml
- Launch me!:
    - Reward: Launch
    - Velocity: RANDOM
```
This would launch the player in a random direction with a random velocity.

### DropItem
Drops the player's held item.

**Example:**
```yml
- Drop item in hand:
    - Reward: DropItem
```
This would drop the player's held item.

### RemoveItem
Drops the player's held item.

**Example:**
```yml
- Remove My Item:
    - Reward: RemoveItem
```
This would completely remove the player's held item.

### DropInventory
Drops the player's entire inventory.

**Example:**
```yml
- Drop my inventory!:
    - Reward: DropInventory
```
This would drop the player's entire inventory.

### LockInventorySlot
Prevents the player from switching their selected hotbar slot for a specified amount of time.

**Parameters:**

* `Time`: Specifies the amount of time in seconds to lock the hotbar slot. It must be set to a positive number or `RANDOM`.

**Example:**
```yml
- Lock my hotbar slot for 15 seconds:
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
```yml
- Make me clutch:
    - Reward: ClutchChallenge
    - ClutchItem: RANDOM
    - Height: 100
```
This would teleport the player 100 blocks up and give them a random item to clutch with.

### GodMode
Makes the player invulnerable to damage and able to fly for a specified amount of time.

**Parameters:**

* `GodModeDuration`: Specifies the amount of time in seconds to make the player have god mode. It must be set to a positive number or `RANDOM`.

**Example:**
```yml
- God Mode:
    - Reward: GodMode
    - GodModeDuration: 10
```
This would make the player invulnerable and able to fly for 10 seconds.

### Invincibility
Makes the player invulnerable to damage for a specified amount of time.

**Parameters:**

* `InvincibilityDuration`: Specifies the amount of time in seconds to make invincible. It must be set to a positive number or `RANDOM`.

**Example:**
```yml
- Invincibility:
    - Reward: Invincibility
    - InvincibilityDuration: 10
```
This would make the player invulnerable for 10 seconds.

### Flight
Makes the player able to fly for a specified amount of time.

**Parameters:**

* `FlightDuration`: Specifies the amount of time in seconds to allow the player to fly. It must be set to a positive number or RANDOM.

**Example:**
```yml
- Give me flight:
    - Reward: Flight
    - FlightDuration: 20
```
This would allow the player to fly for 20 seconds.

### NoCrafting
Makes the player unable to craft for a specified amount of time.

**Parameters:**

* `FlightDuration`: Specifies the amount of time in seconds to make the player unable to craft. It must be set to a positive number or `RANDOM`.

**Example:**
```yml
- No crafting:
    - Reward: NoCrafting
    - NoCraftingDuration: 50
```
This would make the player unable to craft for 50 seconds.

### NoBreaking
Makes the player unable to break blocks for a specified amount of time.

**Parameters:**

* `NoBreakingDuration`: Specifies the amount of time in seconds to make the player unable to break blocks. It must be set to a positive number or `RANDOM`.

**Example:**
```yml
- No breaking:
    - Reward: NoBreaking
    - NoBreakingDuration: 30
```
This would make the player unable to break blocks for 30 seconds.

### NoPlacing
Makes the player unable to place blocks for a specified amount of time.

**Parameters:**

* `NoPlacingDuration`: Specifies the amount of time in seconds to make the player unable to place blocks. It must be set to a positive number or `RANDOM`.

**Example:**
```yml
- No placing:
    - Reward: NoPlacing
    - NoPlacingDuration: 60
```
This would make the player unable to place blocks for 60 seconds.

### AddToWhitelist
Adds the player to the server's whitelist for a specified amount of time. The timer starts counting down the moment they redeem it. They are teleported to the streamer upon joining the server and are given an item that allows them to teleport to the streamer.

**Parameters:**

* `WhitelistDuration`: Specifies the amount of time in seconds to add the player to the server's whitelist. It must be set to a positive number or `RANDOM`.
* `TeleportCooldown`: Specifies the cooldown of the player's teleportation compass. It must be set to a positive number or `RANDOM`. If set to `-1`, the player won't be given a teleportation compass.

**Example:**
```yml
- Add to whitelist:
    - Reward: AddToWhitelist
    - WhitelistDuration: 300
    - TeleportCooldown: 60
```
This would add the player to the server's whitelist for 5 minutes, and allow them to teleport to the streamer every minute.

### AirDrop
Spawns an Air Drop on the player, which contains various helpful items. Air Drops come in 5 rarities: `COMMON`, `UNCOMMON`, `RARE`, `EPIC` and `LEGENDARY`. The items' usefulness and their amount depends on the rarity of the Air Drop. It is recommended to test them out in-game to make sure their point costs are balanced, especially with the `EPIC` and `LEGENDARY` Air Drops.

https://user-images.githubusercontent.com/30177004/235292714-21b55e21-286c-48d9-8b07-e29de8a87f47.mp4

**Parameters:**

* `AirDropRarity`: Specifies the Air Drop's rarity. Must be one of the following values: `COMMON`, `UNCOMMON`, `RARE`, `EPIC`, `LEGENDARY` or `RANDOM`.

**Example:**
```yml
- Spawn Air Drop [Legendary Quality]:
    - Reward: AirDrop
    - AirDropRarity: LEGENDARY
```
This would spawn a Legendary Air Drop on the player, which would most likely contain very good items.

### TNTRun
Activates TNT Run mode for a specified amount of time. When it's activated, blocks below the player will disappear after a short period of time, which is also specified.

**Parameters:**

* `BlockDisappearDelay`: Specifies how long it takes for the blocks below the player to disappear. Must be a whole or decimal number above 0. Recommended value is `0.5`.
* `TNTRunDuration`: Specifies how long TNT Run mode lasts for. Must be a whole number above 0.
* `TNTRunRadius`: Specifies the radius of the blocks destroyed below the player. Must be a whole number above 0. Recommended to keep between 1-3

**Example:**
```yml
- Activate TNT Run:
    - Reward: TNTRun
    - BlockDisappearDelay: 0.5
    - TNTRunDuration: 60
    - TNTRunRadius: 1
```
This would activate TNT Run mode for the player for 60 seconds, meaning blocks will disappear below the player, half a second after stepping on them.