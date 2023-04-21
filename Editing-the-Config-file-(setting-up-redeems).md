# Redeems Guide

The `config.yml` file is located in `plugins\TwitchRewards`. Open it with your favorite text editor.

The redeems are formatted as follows:
```
- RedeemTitle1
  - Reward: RewardType
  - Parameter1: Value
  - Parameter2: Value
```
The RewardType value must be selected from the following list of rewards:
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