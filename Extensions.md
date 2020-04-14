Extensions are categorised sets of commands that add behaviour to Panda.   
If you want to propose for new extensions, feel free to join the [support server](https://discord.gg/AvAsTHW) to do so.

Three management commands are available at all time in Panda : `load`, `unload` and `reload`. They are pretty self explanatory.

## Music
Simple music player for your voice chat parties, playlists, basic player controls.

## Twitter
Allows you to follow Twitter accounts and forward their tweets in a channel of your choice.

This extension needs some extra setup to allow the bot to access the Twitter api to search for users and receive the tweets:

1. Head to https://developer.twitter.com/, hover your account's name on the top right and click on `Apps`.  
You may need to [apply for a developer account](https://developer.twitter.com/en/apply-for-access) to access this page.
3. Click on `Create an app`, fill the required fields and create your app.
4. Go in the `Keys and tokens` and copy your consumer api key and consumer api secret key.
5. Click on the `generate` button and copy the access token and access token secret.
6. Go into the Panda's folder and, inside the `conf` folder, create the file `twitter.json` like so :
```json
{
    "credentials": {
        "consumer_key": "insert your consumer key here",
        "consumer_secret": "insert your consumer secret here",
        "access_token": "insert your access token here",
        "access_token_secret": "insert your access token secret here",
        "__class__": "ConfigElement"
    },
    "__class__": "ConfigElement",
    "follows": {}
}
```
7. Modify `conf/panda.json` and change the `extensions` list to `["music", "twitter"]`.
8. Start/Restart the bot.