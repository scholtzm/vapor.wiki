Vapor runs on all 3 main platforms - Windows, OSX and Linux.

The installation instructions below are for power users.

## Prerequisities

You'll need to install:
- git
- node.js + npm

OSX users can use Homebrew, Linux users should use their favourite package manager.

## Installation

Open command line/terminal and type the following commands:

```sh
git clone https://github.com/scholtzm/vapor.git
cd vapor
npm install
```

Make a copy of "sample.config.json" and rename it to "config.json". Edit the values according to [Configuration guide](../Configuration) in this wiki.

Run the bot:

```sh
node index.js
```

Follow the on-screen instructions. You will most likely have to enter the SteamGuard auth code if you are logging in for the first time. Vapor will automatically save the sentry file which will be used the next time you log in.