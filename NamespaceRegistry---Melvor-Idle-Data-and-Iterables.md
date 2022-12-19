## NamespaceRegistry - Melvor Idle Data and Iterables

You might be wondering why writing something like `game.monsters` into the console window does not actually give any sensible results about the monsters of the game, but instead you are greeted with this `NamespaceRegistry`-object.

These `NamespaceRegistry` objects are sort of wrappers / containers for data. To put it simply, instead of `game.monsters` being an array like:

`game.monsters = [new Monster(), new Monster()]`

It is instead a wrapper object like so:

```js
class MonstersWrapper {
	// Private property, cannot be accessed from outside
	// i.e. game.monsters.monsterArray will not work
	#monsterArr = [new Monster(), new Monster()];

	// Instead, access to monster data is allowed via methods
	forEach(callback) {
		this.#monsterArr.forEach(callback)
	}
}

game.monsters = new MonstersWrapper();
```

So whenever you are faced with a `NamespaceRegistry` object, don't be alarmed, you'll just have to do things a bit differently. For example, to loop through all of the monster objects, you'd do:

```js
game.monsters.forEach(monster => {
	console.log(monster);
});
```

And to find a specific monster by its ID:

```js
game.monsters.find(monster => monster.id === "melvorD:BlackKnight");
// or
game.monsters.getObjectByID("melvorD:BlackKnight")
```

Now, truth to be told, you can actually access the underlying array of monsters directly with:

`game.monsters.allObjects; // [Monster, Monster, Monster, ...]`

But there is probably a reason for why the wrapper exists, so use this at your own risk.