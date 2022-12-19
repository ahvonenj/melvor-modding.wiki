# Game Data and Entity IDs

So where does all the game data actually come from? How does the game know how much Dragon Javelin costs or how much a Shark heals? The answers lie in the following `.json` files:

https://melvoridle.com/assets/schema/gameData.json  
https://melvoridle.com/assets/data/melvorDemo.json  
https://melvoridle.com/assets/data/melvorFull.json  
https://melvoridle.com/assets/data/melvorTotH.json

The first file, `gameData.json` is a schema file, which mainly contains structural and descriptive information, but no "raw values" like item costs or food healing values. This file ties rest of the files together nicely in a sense that it is, for example, a good place to go looking for item/monster/etc IDs. You could think of this file as sort of a _database structure definition_.

The game data itself is separated into the `melvorDemo`, `melvorFull` and `melvorTotH` json-files. These files together basically form a _database_ for the game. `melvorTotH.json` contains data related to the Throne of the Herald expansion and, e.g. the items of that expansion specifically. As for the `melvorDemo` and `melvorFull` files... well they contain everything else, so the non-expansion data, but it is not very clear whether you'll find your Shark healing data from the former or from the latter - there's a trick you can use though (or just trial and error).

If you would like to know how the game knows how much a shark heals, you should start by basically `CTRL+F`ing the `gameData.json` file for "Shark". You want to know the ID of the Shark item and searching for it should return something like `"melvorD:Shark"`. Now the important thing to note here is the prefix `melvorD:` - this prefix can be one of `melvorD`, `melvorF` or `melvorTotH` and by looking at this id, you now know where the item data iself is located.

`melvorD` corresponds to the `melvorDemo.json`, `melvorF` corresponds to the `melvorFull.json` and lastly `melvorTotH` corresponds to the `melvorTotH.json` file.

Now that you have the item ID for the shark, `melvorD:Shark`, and you know to search for this id in the `melvorDemo.json` file, you can go do just that. You can search with both `melvorD:Shark` and just `Shark` and you should eventually bump into something like this:

```json
{
  "id": "Shark",
  "productID": "melvorD:Shark",
  "perfectCookID": "melvorD:Shark_Perfect",
  "baseExperience": 186,
  "level": 70,
  "baseInterval": 8000,
  "baseQuantity": 1,
  "categoryID": "melvorD:Fire",
  "itemCosts": [
    {
      "id": "melvorD:Raw_Shark",
      "quantity": 1
    }
  ],
  "gpCost": 0,
  "scCost": 0
}
```

And this:

```json
{
"id": "Shark",
"name": "Shark",
"category": "Cooking",
"type": "Food",
"media": "assets/media/bank/shark_cooked.png",
"ignoreCompletion": false,
"obtainFromItemLog": false,
"golbinRaidExclusive": false,
"sellsFor": 674,
"itemType": "Food",
"healsFor": 20
}
```

And there you have it - item data for Shark!