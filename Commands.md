## /setclientid
Usage: `/setclientid <CLIENT ID>`

Sets the Client ID for linking Twitch.

## /setaccesstoken
Usage: `/setaccesstoken <ACCESS TOKEN>`

Sets the Access Token for linking Twitch.

## /redeemsstatus
Usage: `/setaccesstoken`

Sends the Twitch Client status.

## /addstreamer
Usage: `/addstreamer <Twitch username>`

Adds a Twitch Streamer.
## /removestreamer
Usage: `/removestreamer <Twitch username>`

Removes a Twitch Streamer.

## /setredeemplayers
Usage: `/setredeemplayers <Minecraft username/s>`

Sets the players whom you want the streamer's redeems to affect in-game.

You should run `/addstreamer` first.
If you want multiple players to be affected by the redeems, run `/setredeemplayers <Minecraft usernames here, separated by spaces>`.

For example: `/setredeemplayers Gameoholic_ Alex123`. In this case, both `Gameoholic_` and `Alex123` will be affected by redeems.
In this case: `/setredeemplayers Gameoholic_` only Gameoholic will be affected.

## /startredeems
Usage: `/setaccesstoken`

Sends the Twitch Client status.

## /pauseredeems
Usage: `/pauseredeems`

Pauses the Twitch Client. **WARNING: This command isn't fully supported yet, it's better to restart the server instead.**

## /testredeem
Usage: `/testredeem <streamer twitch username> <redeem title>`

Activates the specified redeem.