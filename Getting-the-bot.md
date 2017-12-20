## Cloning vs downloading

Downloading is straightforward but the update process can be a hassle.  
Cloning adds a software dependency (Git), but is the preferred way to get the bot as it makes the update process *very* easy.


## Downloading

1. On [the main page](https://github.com/PapyrusThePlant/MusicPanda) of the repository, click the `Clone or download` button
2. Click the `Download ZIP` button on the popup that appeared to download the archive containing the current version of the bot's repository
3. Extract the archive's content at your desired location

## Cloning

1. Install [Git](https://git-scm.com/downloads)  
    * On windows, make sure to check those options during the installation process : `Use Git from Git Bash only`, `Checkout Windows-style, commit Unix-style endings` and `Use MinTTY`.
    * You will be able to open Git Bash by right-clicking in a folder and selecting `Git Bash here`
2. Open a terminal in your desired location (on Windows use Git Bash) and type
    ```
    git clone https://github.com/PapyrusThePlant/MusicPanda
    ```
    This will create a folder named `MusicPanda` containing this repository.

## Updating
* To update the bot when you downloaded the repository as a ZIP file, you'll have to repeat the download process and replace the files manually, this can be unconvenient and prone to error.

* To update the bot when you cloned the repository, open a terminal in your bot's folder (on Windows use Git Bash) and simply type
    ```
    git pull
    ```