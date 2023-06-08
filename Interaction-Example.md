Buttons, String select menus... etc.

This handler handles all possible components interactions, just provide the interaction custom ID. Example:

```javascript
module.exports = {
    customId: String, // The interaction customId.
    run: function (...args) { } // The main function to execute the code, make sure to provide all the required args/parameters!
};
```