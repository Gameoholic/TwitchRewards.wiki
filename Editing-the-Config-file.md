# Redeems Guide

The `config.yml` file is located in `plugins\TwitchRewards`. Open it with your favorite text editor.

The redeems are formatted as follows:
```
- RedeemTitle
  - Reward: RewardType
  - Parameter1: Value
  - Parameter2: Value
```
`RewardTitle` must match the reward title on your Twitch channel.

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

# Rewards

### PotionEffect
This redeem gives a potion effect to the player.

**Parameters:**
* `Effect`: Specifies the type of potion effect to give to the player. It must be set to a value from [PotionEffectType](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html) or `RANDOM`. Example: `DARKNESS`, `SPEED`, `RANDOM`.
* `Duration`: This parameter specifies the duration of the potion effect in seconds. It must be set to a positive number or `RANDOM`.
* `Amplifier`: This parameter specifies the strength of the potion effect. It must be set to a number between 1-255 or `RANDOM`.

**Example:**
To give the player a random effect for 30 seconds with an amplifier of 2, you would use the following redeem:
```
- Give me a random potion effect!
    - Reward: PotionEffect
    - Effect: RANDOM
    - Duration: 30
    - Amplifier: 2
```

### GiveItem
This redeem gives a potion effect to the player.

**Parameters:**
* `Item`: Specifies the item to give to the player. It must be a valid Material value from [Bukkit Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) or `RANDOM` to randomly select an item. Example: `DIAMOND_SWORD`, `APPLE`, `RANDOM`.

**Example:**
To give the player a random effect for 30 seconds with an amplifier of 2, you would use the following redeem:
```
- Give me a random potion effect!
    - Reward: PotionEffect
    - Effect: RANDOM
    - Duration: 30
    - Amplifier: 2
```