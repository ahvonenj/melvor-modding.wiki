# Extra Information

## How are all of the Adventure Mode health values multiplied by 100?

There's a simple answer to this. In `main.js`, the game defines a variable named `numberMultiplier` in the global scope, which is then used to multiply all health values in many different parts of the game code. The full line of code looks like this:

`numberMultiplier = game.currentGamemode.hitpointMultiplier;`