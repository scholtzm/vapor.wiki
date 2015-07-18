Vapor runs on all 3 main platforms - Windows, OSX and Linux.

The installation instructions below are for slightly advanced users.

If you are having trouble running `npm install`, you might have to run it as `sudo npm install`.

[TL;DR version for power users](#tldr-version-for-power-users) is at the bottom.

## Prerequisities

You'll need to install:
- node.js v0.12 or higher
- npm

Installation package available @ [nodejs.org](https://nodejs.org/download/) contains both.

Alternatively, OSX users can use Homebrew, Linux users should use their favourite package manager.

## Installation

If you have git installed, open command line/terminal and type the following commands:

```sh
git clone https://github.com/scholtzm/vapor.git
cd vapor
npm install
```

Alternatively, you can download this [ZIP file](https://github.com/scholtzm/vapor/archive/master.zip). Next, unpack this file, open command line/terminal in this folder and run:

```sh
npm install
```

Make a copy of "sample.config.json" and rename it to "config.json". Edit the values according to [Configuration guide](../Configuration) in this wiki.

Run the bot:

```sh
node index.js
```

Follow the on-screen instructions. You will most likely have to enter the SteamGuard auth code if you are logging in for the first time. Vapor will automatically save the sentry file which will be used the next time you log in.

Updating using git is extremely simple. Just run:

```sh
cd vapor
git pull
npm install
```

If you installed by downloading ZIP file, simply download the latest version and copy over `data` folder and config file(s) from your previous installation.

## TL;DR version for power users

```sh
git clone https://github.com/scholtzm/vapor.git
cd vapor
npm install
cp sample.config.json config.json
vim config.json
```

Edit the values according to [Configuration guide](../Configuration) in this wiki.

```sh
node index.js
```

To update, run these commands once in a while:

```sh
cd vapor
git pull
npm install
```