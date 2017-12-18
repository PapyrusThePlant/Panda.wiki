# Warning

A token is essentially your bot's login and password combined. If a malicious person got its hands on it, it could log in your bot's account and do nasty things on the bot's behalf, like spam the servers and members your bot as access to with harmful links or mentions.

**Do not share this token anywhere nor with anyone.**

# Getting the bot token

In order to get a bot token, you need to create a bot app, thankfully doing so is very easy.

1. Make sure you’re logged in on the [Discord website](https://discordapp.com/)
2. Go to the [applications page](https://discordapp.com/developers/applications/me)
3. Click on the `New App` button
4. Choose a name and avatar for your bot, add a description, leave the redirect URIs blank and click `Create App`  
You will be able to change the bot's name and avatar at will later if you didn't name it `Music Panda` or didn't use [this](https://github.com/PapyrusThePlant/MusicPanda/blob/master/images/panda.jpg) image :)

    ![step 4](https://i.imgur.com/pkDxRYq.png)
5. Click on the `Create a Bot User` button under the app's details and confirm your decision.

    ![step 5](https://i.imgur.com/bxY8Rai.png)
6. If you want others to be able to invite your bot, you can tick the `Public Bot` checkbox  
Leave `Require OAuth2 Code Grant` unchecked

    ![step 6](https://i.imgur.com/JP87Ny3.png)
7. You can click to reveal your token like on the above image

# Inviting a bot to a server

To invite a bot to a server, you need its invite URL.

1. On the bot's application page, find its `Client ID`. In this example it is 392306755033497602

    ![step 6](https://i.imgur.com/jphVkwK.png)
2. In the following URL, replace `CLIENT_ID` by the client ID you got on step 1
    ```
    https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID&scope=bot
    ```  
    Following the same example, the URL would be https://discordapp.com/oauth2/authorize?client_id=392306755033497602&scope=bot

3. You can now click on the link you just created and invite your bot to any server you have the `Manage Server` permission on.

Note that the bot from this example has been deleted and using the example link will lead to a page saying `Unknown Error`

[//]: # (Album with all the previous screenshots : https://imgur.com/a/5wSen)