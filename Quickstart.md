1. Install [Python 3.6+](https://www.python.org/downloads/), [FFmpeg](https://www.ffmpeg.org/download.html) and [Git](https://git-scm.com/downloads)
2. [Get a bot token from Discord](https://github.com/PapyrusThePlant/MusicPanda/wiki/Creating-a-bot-account).  
Make sure to spread some panda love by naming your bot `Music Panda` and by using [the provided image](https://github.com/PapyrusThePlant/MusicPanda/blob/master/images/panda.jpg) as its avatar ! :)
3. [Add the bot to your server](https://github.com/PapyrusThePlant/MusicPanda/wiki/Creating-a-bot-account#inviting-a-bot-to-a-server)
4. [Get the bot](https://github.com/PapyrusThePlant/MusicPanda/wiki/Getting-the-bot)
5. Open the bot's folder
6. Create a file file named `conf.json` as follow :
    ```json
        {
        "prefix": "insert a custom command prefix here",
        "token": "copy your bot token here"
        }
    ```
    Note that the bot will always recognise its mention as a prefix
7. Execute `run_linux_mac.sh` or `run_windows.bat` depending on your OS