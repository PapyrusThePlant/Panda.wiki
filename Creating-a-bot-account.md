## Warning

A token is essentially your bot's login and password combined. If a malicious person gets its hands on it, it could log in your bot's account and do nasty things on the bot's behalf, like spam the servers and members your bot as access to with harmful links or mentions.

**Do not share this token anywhere nor with anyone.**

## Getting the bot token

In order to get a bot token, you need to create a bot app, thankfully doing so is very easy.

1. Go to the [applications page](https://discordapp.com/developers/applications/me) and login if necessary.
2. Click on the `New Application` button, choose a name and click `Create`.  
    You can set the application's icon and description here (some convenient and exclusive Panda images are included in the bot's folder).
3. In the left side menu, go to `Bot`, click on the `Add Bot` button and confirm.  
    If you see an error stating "Too many users have this username, please try another." You will need to go back to `General informations` and change your application's name.
4. You can find your bot's token on this page, this is also where you can regenerate it in case it is leaked somewhere.
    ![](images/bot_token.png)

## Inviting a bot to a server

To invite a bot to a server, you need its invite URL.

1. On the bot's application page, find its `Client ID`. In this example it is 320554894865989632
    ![](images/client_id.png)
2. In the following URL, replace `CLIENT_ID` by the client ID you got on step 1
    ```
    https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID&scope=bot
    ```  
    Following the same example, the URL would be https://discordapp.com/oauth2/authorize?client_id=320554894865989632&scope=bot
3. You can now paste the link you just created in your browser and invite your bot to any server you have the `Manage Server` permission on.

Note that the bot from this example is private, you cannot invite it yourself to another server.
