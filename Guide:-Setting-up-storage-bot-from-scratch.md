Before starting this guide, you should be familiar with [Installation](../Installation) and [Configuration](../Configuration)

The goal of this guide is to setup a simple personal storage bot which will accept trade offers only from admins and no one else. It also shows you how to setup simple bot from existing plugins without doing any actual programming.

## Installation

Just to keep this guide complete, here are the installation steps. These are explained in-depth in the Installation wiki page.

```sh
git clone https://github.com/scholtzm/vapor.git  # clone the repo or download and unzip the repo
cd vapor                                         # change directory to vapor
npm install                                      # installs all dependencies
cp sample.config.json config.json                # makes copy of the sample.config.json file
```

Next, we will install one external plugin. Make sure you are in the Vapor folder, then run:

```sh
npm install git+https://github.com/scholtzm/vapor-storehouse.git.
```

Alternatively, you can download the ZIP file from [vapor-storehouse repo](https://github.com/scholtzm/vapor-storehouse/), unzip the contents into Vapor's `node_modules` folder and then run `npm install` in this new folder.

## Configuration

It's time to edit the `config.json`. Open it in your favourite text editor and edit it according to [Configuration guide](../Configuration).

It's important to load couple plugins:

```json
"plugins": {
  "decline-group-invites": {},
  "decline-friend-requests": {},
  "vapor-storehouse": {}
}
```

We are loading 2 built-in plugins and 1 external plugin:
- `decline-group-invites` - since we don't want our bot to be spammed with group invites
- `decline-friend-requests` - since only admins are going to interact with it
- `vapor-storehouse` - which will handle all incoming trade offers automatically

And that's it. You can now start your bot:

```sh
node index.js
```

If you did everything correctly, the bot will now accept trade offers only from admins (list of Steam IDs defined in `config.json` file).
