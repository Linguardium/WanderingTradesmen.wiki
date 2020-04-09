Make a LibCD tweaker script and place it in `resources\data\<yourmodid>\tweakers\`
 - Understand that LibCD supports more languages than just javascript, but for this demonstration we will use javascript.

```javascript

var TraderTweaker = libcd.require("Tradesmen.TraderTweaker");

TraderTweaker.addTrader(<trader_id>,<trader_name>, <trader_texture>, <trader_animal>,
    [
        <common trades>
        TraderTweaker.makeTrade(<itemid>,<price>,<count>,<max_trades>,<experience>),
        <more trade items>
    ],
    [
        <rare trades>
    ]);

```

* **trader_id** - A unique identifier for the trader. It should be in the format of `"namespace:your_trader_id"`
* **trader_name** - A translatable name for your trader. If it does not exist in your language file, it will be used as literal text. 
   - "Dirty Hobo" becomes "Dirty Hobo" 
   - "entity.tradesmen.hobo.name" could be "Not a Hobo...Trust Me"
* **trader_texture** - the Resource location for your trader's skin
* **trader_animal** - the entity id of the animal that spawns with the trader (only 1 animal spawns with each trader)
* **<common_trades>** - This is a section of common trades that will be generated for the trader. 3 trades will be chosen from this section
* **<rare_trades>** - This is a section of rare trades. 1 trade will be chosen from this section

click here for info on [Trades](Trades)


Example script:
```javascript
var TraderTweaker = libcd.require("Tradesmen.TraderTweaker");

TraderTweaker.addTrader("tradesmen:beef_trader","entity.tradesmen.carltwo.name", "tradesmen:textures/entity/taco_man.png", "minecraft:cow",
    [
        TraderTweaker.makeTrade("minecraft:rotten_flesh",1,4,4,1)
    ],
    [
        TraderTweaker.makeTrade("minecraft:cooked_beef",1,4,4,1),
    ]);

```

If you are using a translatable name, make sure to add the name to your language files:

`en_us.json`
```json
{
  "entity.tradesmen.carltwo.name": "Carl II"
}
```