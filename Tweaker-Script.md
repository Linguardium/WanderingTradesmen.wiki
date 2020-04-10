Make a LibCD tweaker script and place it in `resources\data\<yourmodid>\tweakers\` for mod makes or `\data\<your modpack namespace>\tweakers` for modpack makers
 - Understand that LibCD supports more languages than just javascript, but for this demonstration we will use javascript.

```javascript

var TraderTweaker = libcd.require("Tradesmen.TraderTweaker");

TraderTweaker.addTrader(  TraderTweaker.makeTrader(trader_id)
                            .name(trader_name)
                            .texture(trader_texture)
                            .clothes(trader_clothes_texture)
                            .hat(trader_hat_texture)
                            .animal(trader_animal),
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
* **trader_texture** - Optional. defaults to all skin. the Resource location for your trader's skin
* **trader_clothing_texture** - Optional. defaults to vanilla wandering trader. the Resource location for your trader's clothing. This is a full 64x64 texture applied over the skin texture.
* **trader_hat_texture** - Optional. The Resource location for your trader's hat. This is a full 64x64 texture applied over the clothing texture.
 - Both clothing and hat textures support colormapping. use .colorLong(\<clothing color long\>, \<hat color long\>), .colorInt([R,G,B],[R,G,B]) or .colorFloat([R,G,B],[R,G,B])  {colorFloat uses values of 0.0 - 1.0}
* **trader_animal** - the entity id of the animal that spawns with the trader (only 1 animal spawns with each trader)
* **<common_trades>** - This is a section of common trades that will be generated for the trader. 3 trades will be chosen from this section
* **<rare_trades>** - This is a section of rare trades. 1 trade will be chosen from this section

click here for info on [Trades](Trades)


Example script:
```javascript
var TraderTweaker = libcd.require("Tradesmen.TraderTweaker");

TraderTweaker.addTrader( TraderTweaker.makeTrader("tradesmen:sexy_butcher")
                            .name(entity.tradesmen.carlone.name)
                            .clothes("tradesmen:textures/entity/clothes/apron.png")
                            .colorLong(0x4d2904,null)
                            .hat("tradesmen:textures/entity/hats/strawhat.png")
                            .animal("minecraft:cow"),
                            [
        TraderTweaker.makeTrade("minecraft:beef@4",1,4,1),
        TraderTweaker.makeTrade("minecraft:beef@8",1,4,1),
        TraderTweaker.makeTrade("minecraft:beef@64",1,4,1)
        ],
    [
        TraderTweaker.makeTrade("minecraft:cooked_beef@64",1,4,1)
    ]);

```

If you are using a translatable name, make sure to add the name to your language files:

`en_us.json`
```json
{
  "entity.tradesmen.carlone.name": "All Beef"
}
```