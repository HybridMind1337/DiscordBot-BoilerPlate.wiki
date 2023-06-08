[Application command structures](https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-structure)

Example command: 

```javascript
const { } = require('discord.js');

module.exports = {
    command_data: {
        name: String,
        description: String,
        type: Number,
        options: Array[Object],
    },
    role_perms: Array[String],
    developers_only: Boolean,
    owner_only: Boolean,
    cooldown: String,
    logger: Boolean,
    category: String,
    run: function (...args) { }
};
```