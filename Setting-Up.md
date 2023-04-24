# Heads up! The documentation is not updated and is only relevant to v1.3. Please allow me a day to update it to the latest version! You can still try and follow the instructions, it's all pretty much the same.
# Plugin installation
The plugin is for versions 1.19+ and requires a Spigot server. To download the `.jar` file go to [the Releases page](https://github.com/Gameoholic/TwitchRewards/releases) and download the latest version.
Put the `.jar` file in your plugins folder, and restart your server. To see if the plugin is installed try running the command `/startredeems`.

# Customizing your redeems
Before setting up the plugin, you _must_ edit the *config* file to set your redeems and customize them.

See [Editing the Config file](https://github.com/Gameoholic/TwitchRewards/wiki/Editing-the-Config-file)

After editing the config file, use `/reload` to apply the changes, or restart the server (restarting is the safer option). If all goes well, you will see the following messages in chat: 

![image](https://user-images.githubusercontent.com/30177004/234111329-996e5dc8-3428-4f1f-b45e-0cece83e5580.png)

If you received an error instead, see [Handling Errors](https://github.com/Gameoholic/TwitchRewards/wiki/Handling-Errors).

You may test redeems by running `/testredeem <streamer twitch username> <redeem title>`.

# Linking to Twitch
This part will only take a minute, it's simpler than it looks :)

Upon running the command `/startredeems` for the first time you'll receive the following message:

![image](https://user-images.githubusercontent.com/30177004/234112065-b5a38d87-076a-4107-9e5e-98e2ae206dde.png)

Follow the following instructions:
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

**Step 6 needs to be done for every streamer you want to listen to redeems from:**

6. Run `/addstreamer <twitch streamer username>` and `/setredeemplayers <your Minecraft username here>`. 

If you want multiple players to be affected by the redeems, run `/setredeemplayers <Minecraft usernames here, separated by spaces>`.
For example: 

`/addstreamer ph1lza`

`/setredeemplayers Gameoholic_ Alex123`

In this example, every time someone redeems their channel points on `Ph1lza`'s channel, both `Gameoholic_` and `Alex123` will be affected.

7. Run `/startredeems`. You will be asked to confirm whether your streamer setup is correct:

![image](https://user-images.githubusercontent.com/30177004/234113255-97b58d08-6f8c-4226-b6fc-0688fa5306e4.png)

If you want to remove a streamer, simply type `/removestreamer <twitch username>`.

To start listening for redeems, type `/startredeems` again.

If all goes well, you will receive the following message:

![image](https://user-images.githubusercontent.com/30177004/234113457-d2938243-bce0-43d7-94d2-236101c3395f.png)

If you received an error instead, see [Handling Errors](https://github.com/Gameoholic/TwitchRewards/wiki/Handling-Errors).


**And that's it! The plugin is now linked to your Twitch account, and redeems will start coming through.**

This process only needs to be done once. If you restart the server just run `/startredeems` again :)

_Note: If you want to change the streamer, target another player or make changes to the config file after running `/startredeems`, you must restart the server first._

See [Commands](Commands) for more information.