## Set Up Working Environment
1. install writing software and development software
  * [Git](https://git-scm.com/downloads): version control software
  * [node.js](https://nodejs.org/zh-cn/download/): development dependencies
    :bulb: recommend to use [nvm](https://github.com/nvm-sh/nvm#installing-and-updating) to install and manage node.js, which is the node.js version manager. On macOS and Linux systems [install using the command line](https://github.com/nvm-sh/nvm#install--update-script); for Windows systems you can install [nvm-windows](https://) github.com/coreybutler/nvm-windows#installation--upgrades).
  * [Typora](https://typora.io/): an open source Markdown editor for writing
  * [VS Code](https://code.visualstudio.com/Download): A code editor from Microsoft for development

2. download the VuePress template two-dishes-one-fish, there are two ways:
  * method 1: download from the terminal by typing the following command and pressing `Enter`.
    ```shell
    git clone https://github.com/Benbinbin/two-dishes-one-fish.git
    ```
  * method 2: download ZIP package from the [Github repository](https://github.com/Benbinbin/two-dishes-one-fish)
    ![download ZIP package from Github repository](https://user-images.githubusercontent.com/40909550/123944994-43de5000-d9d0-11eb-8ab3-469cdffdb9e6.png)

3. install VuePress dependencies
  * open the project folder :file_folder: `two-dishes-one-fish` using VS Code Editor
  * click (menu bar) `View(V)` -> `Terminal` to open the terminal (or use the shortcut <code>Ctrl+`</code> to open the terminal)
  * enter the following command in the terminal and press `Enter` to install the project dependent packages
    ```shell
    npm install
    ```

## Project Structure