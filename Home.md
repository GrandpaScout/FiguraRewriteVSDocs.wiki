**Did you get to this wiki from a direct link? First read the instructions below and then click `<> Code` in the top-left to reach the docs files.**

# Installing the Docs
The very first thing you should do before you install this documentation is to make sure [Sumneko's Lua Server](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) is installed in VSCode as the docs rely on it.

## Automatic Installation
Don't want to deal with the installation process?  
There's an installer included for automatic installation and updating of the docs.
<details>
<summary><b>Click to view</b></summary>
<dl><dd>

If you want something to install the docs for you, right click the image below and click <kbd>Save link as...</kbd> to download the installer.  
[<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/install.svg"
  width="32" height="30.545" title="install.bat" alt="installer file">
</img><sup><samp>install.bat</samp></sup>](
  https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/install.bat
)

Once you download the file, put it in the folder you wish to install the docs in.  
Put it in the same spot as your avatar's <samp>*avatar.json*</samp> file.

> **⚠&ensp; WARNING**  
> Dragging the docs into the <samp>*figura/avatars*</samp> folder is no longer supported as of `0.1.2` `V8`.  
> It will still work, but no guarantees are made due to upcoming Figura changes.
>
> If you wish to undo this, open the `.luarc.json` file the installer creates and uncomment lines 7-12.

If you are on Windows, just double‑click the file to start it.  
If you are on Linux, run the file with `bash ./install.bat`.

</dd></dl>
</details>
<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/seperator.png"
  width="100%" height="1">
</img>

## Manual Installation
Want to do everything by yourself or just don't trust the installer?  
Here's the instructions for manually installing the docs.
<details>
<summary><b>Click to view</b></summary>
<dl><dd>

## Selecting the Correct Version.
<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/branch-menu.png"
  width="302" height="406" align="right">
</img>

First, determine which version of the docs you need.

If the version you need is the latest available version of Figura, skip to the next step.

If the version you need is not the latest available version of Figura, click `├┘ Latest ▾` and select the version you need.  
Do not select "upcoming" unless you know what you are doing.
<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/seperator.png"
  width="100%" height="1">
</img>

## Checking the Selected Version
<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/readme-version.png"
  width="387" height="319" align="right">
</img>

If you are not sure which version you have selected, view the README below the file list. It will contain the Figura version that the currently selected branch represents.
<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/seperator.png"
  width="100%" height="1">
</img>

## Downloading the Docs
<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/code-menu.png"
  width="405" height="373" align="right">
</img>

Click the `<> Code ▾` button and click "Download ZIP"

Once the zip is downloaded, open it and go to the `src` folder.  
Drag the contents of that folder to folder that contains your avatar's <samp>*avatar.json*</samp> file.

> **⚠&ensp; WARNING**  
> Dragging the docs into the <samp>*figura/avatars*</samp> folder is no longer supported as of `0.1.2` `V8`.
> It will still work, but no guarantees are made due to upcoming Figura changes.
>
> If you wish to undo this, open the `.luarc.json` file and uncomment lines 7-12.

<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/seperator.png"
  width="100%" height="1">
</img>

</dd></dl>
</details>

<hr/>
<br/>

# Troubleshooting
**If you have no issues, feel free to skip this section.**

If the docs don't seem to be working, there are several things you can try to fix them.

## Make Sure You Have the Lua Server
Make sure you have [Sumneko's Lua Server](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) installed as the docs will not work without it.

<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/luaserver-test.png"
  width="250" height="46" align="right">
</img>
You can quickly test if it is installed properly by typing `local variable` into a lua file and hovering over *`variable`*. You should get something similar to the image on the right.
<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/seperator.png"
  width="100%" height="1">
</img>

## Reload Visual Studio Code
If you installed the docs while VSCode was running, you might need to reload it so the docs can be found.

To reload VSCode, press <kbd><kbd>Ctrl</kbd>**+**<kbd>Shift</kbd>**+**<kbd>P</kbd></kbd> or <kbd>F1</kbd>, type `>reload window`, and press <kbd>Enter</kbd>.
<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/seperator.png"
  width="100%" height="1">
</img>

## Make sure the docs were installed correctly
If you installed the docs with the automatic installer, launch it again and see if a **<samp>[C]</samp>** option appears. If it does not, try installing again.  
(If it does, just press enter twice without inputting anything else to exit.)

If you installed the docs manually, make sure the `.vscode` folder is in the same folder as the `.code‑workspace` file and make sure the `.luarc` file exists.

If you installed the docs in a single avatar, make sure you are opening the `.code‑workspace` file inside of that avatar's folder.

<hr/>
<br/>

# Using the Docs
Once you have installed the docs, you can now open the `.code‑workspace` file to open VSCode and begin coding.

If you used the installer, the file will be called `<FOLDER_NAME>.code‑workspace`.  
If you installed manually, the file will likely be called `avatar.code‑workspace`.

## General Usage
<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/doc-test.png"
  width="325" height="270" align="right">
</img>
To check if the docs are working, type `player` into a lua file and hover over it with your cursor. Something similar to the image on the right should appear.

Once you have confirmed the docs are working, just start typing. As you type, the Language Server will start suggesting classes, functions, methods, and so on.

If you do not understand how to use a function, class, or method or what it does, hover over it to receive help for it.  
Some larger classes may require scrolling down to get to the description.
<img
  src="https://raw.githubusercontent.com/wiki/GrandpaScout/FiguraRewriteVSDocs/seperator.png"
  width="100%" height="1">
</img>
