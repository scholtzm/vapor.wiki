Running multiple clients is fairly simple.

Usually, you can run Vapor like this:

```sh
node index.js
```

Your `config.json` which is in the same folder is automatically used as the main config file.

However, the first command is equal to:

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