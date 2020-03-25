1. Install [Python 3.6](https://www.python.org/downloads/) or newer, [FFmpeg](https://www.ffmpeg.org/download.html) and [Git](https://git-scm.com/downloads)
2. [Get a bot token from Discord](https://github.com/PapyrusThePlant/Panda/wiki/Creating-a-bot-account).  
Make sure to spread some panda love by naming your bot `Panda` or `Music Panda` and by using one of the [the provided images](https://github.com/PapyrusThePlant/Panda/blob/master/images) as its avatar ! :)
3. [Add the bot to your server](https://github.com/PapyrusThePlant/Panda/wiki/Creating-a-bot-account#inviting-a-bot-to-a-server)
4. [Get the bot](https://github.com/PapyrusThePlant/Panda/wiki/Getting-the-bot)
5. Open the bot's folder
6. Create the folder `conf` and the folder `logs`
7. Inside the `conf` folder, create a file file named `panda.json` as follow :
    ```json
        {
        "prefix": "insert a custom command prefix here",
        "token": "copy your bot token here",
        "extensions": ["music"]
        }
    ```
    Note that the bot will always recognise its mention as a prefix
8. Execute `run_linux_mac.sh` or `run_windows.bat` depending on your OS