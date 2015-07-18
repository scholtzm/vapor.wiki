## Running multiple Vapor clients

Running multiple clients is fairly simple.

Usually, you can run Vapor like this:

```sh
node index.js
```

Vapor automatically assumes there's a `config.json` in the same folder as `index.js`.

The first command is equal to:

```sh
node index.js ./config.json
```

This allows you to run multiple Vapor clients by having multiple separate config files:

```sh
node index.js ./config1.json
node index.js ../../config2.json
node index.js /full/path/to/config3.json
```

Managing multiple Vapor clients is outside of the scope of this project. For managing multiple node processes, you can use PM2, Forever or other node.js process manager.

## Using environment variables for username/password

It's possible to use environment (ENV) variables when logging into Steam using Vapor. This means, you can completely omit values `username` and `password` from the `config.json` file.

The environment variables Vapor uses are:
- `VAPOR_USER` for username
- `VAPOR_PASS` for password

Environment variables are prioritized over the values set in `config.json`.

You can run your bot like this:

```sh
VAPOR_USER=username VAPOR_PASS=password node index.js
```

Replace `username` and `password` with actual valid values.