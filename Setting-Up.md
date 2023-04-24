# Heads up! The documentation is not updated and is only relevant to v1.3. Please allow me a day to update it to the latest version! You can still try and follow the instructions, it's all pretty much the same.
# Plugin installation
The plugin is for versions 1.19+ and requires a Spigot server. To download the `.jar` file go to [the Releases page](https://github.com/Gameoholic/TwitchRewards/releases) and download the latest version.
Put the `.jar` file in your plugins folder, and restart your server. To see if the plugin is installed try running the command `/startredeems`.

# Customizing your redeems
Before setting up the plugin, you must edit the *config* file to set your redeems and customize them.

See [Editing the Config file](https://github.com/Gameoholic/TwitchRewards/wiki/Editing-the-Config-file)

After editing the config file, use `/reload` to apply the changes. If all goes well, you will see this message in chat: 

![dIxxytT - Imgur](https://user-images.githubusercontent.com/30177004/233657165-9207c1b7-ccda-4b69-a844-05427f9892fc.png)

(Don't worry about the warning, it only applies if you've ran `/startredeems` before)

If you received an error instead, see [Handling Errors](https://github.com/Gameoholic/TwitchRewards/wiki/Handling-Errors).

You may test redeems by doing `/testredeem <redeem title>`

# Linking to Twitch
This part will only take a minute, it's simpler than it looks :)

Upon running the command `/startredeems` for the first time you'll receive the following message:

![image](https://user-images.githubusercontent.com/30177004/233658102-d227632c-70b4-4aac-9aa2-2518b870782d.png)

Follow the instructions on-screen:
1. Go to [https://twitchtokengenerator.com/](https://twitchtokengenerator.com/)
2. Select `Custom Scope Token`.

![vXEevLA - Imgur](https://user-images.githubusercontent.com/30177004/233658923-7ee9f0dd-c636-4525-a29b-3e877a6609d9.png)

3. Scroll down and enable `channel:read:redemptions`.

![image](https://user-images.githubusercontent.com/30177004/233659060-5ceda4ac-03f7-4e8f-b0c0-42ac3cb67ff4.png)

4. Click `Generate Token` then click `Authorize`

![image](https://user-images.githubusercontent.com/30177004/233659227-8d4f7b29-da2a-4b23-b9e2-d23974b8af24.png)

![image](https://user-images.githubusercontent.com/30177004/233659355-6f8caa06-f1a5-47be-9a31-4339667e91a0.png)

5. Copy the `ACCESS TOKEN` and `CLIENT ID` to your clipboard

![image](https://user-images.githubusercontent.com/30177004/233660872-b1147f9c-e5fa-4c3c-a9b9-20aafd986e7f.png)

Run `/setclientid <client ID here>` and `/setaccesstoken <access token here>`.

6. Run `/setstreamer <streamer username here>` and `/setredeemplayer <your Minecraft username here>`. 

If you want multiple players to be affected by the redeems, run `/setredeemplayer <Minecraft usernames here, separated by spaces>`.
For example: `/setredeemplayer Gameoholic_ Alex123`. In this case, both `Gameoholic_` and `Alex123` will be affected by redeems.

7. Run `/startredeems`. If all goes well, you will receive a message like this:
![image](https://user-images.githubusercontent.com/30177004/233662724-e7753aec-ba35-4ca4-abbf-f9672c4ff915.png)

If you received an error instead, see [Handling Errors](https://github.com/Gameoholic/TwitchRewards/wiki/Handling-Errors).


**And that's it! The plugin is now linked to your Twitch channel and redeems should come through.**

This process only needs to be done once. If you restart the server just run `/startredeems` again :)

_Note: If you want to change the streamer, target another player or make changes to the config file, you must restart the server for the changes to take effect._

See [Commands](Commands) for more information.