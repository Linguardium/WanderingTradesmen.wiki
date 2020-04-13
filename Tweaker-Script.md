Make a LibCD tweaker script and place it in `resources\data\<yourmodid>\tweakers\` for mod makes or `\data\<your modpack namespace>\tweakers` for modpack makers
 - Understand that LibCD supports more languages than just javascript, but for this demonstration we will use javascript.

At the top of the script, include the TraderTweaker from the mod. You can call the variable whatever you would like, in the examples I use the "TraderTweaker" variable to reference it.

```javascript
var TraderTweaker = libcd.require("Tradesmen.TraderTweaker");
```

next, add a trader. see [Trader](Trader) for information on generating a Trader and [Trades](Trades) for creating trades.
```javascript
TraderTweaker.addTrader( <trader_id> , <trader_object> );
```

* **trader_id** - A unique identifier for the trader. It should be in the format of `"namespace:your_trader_id"`. 
   - Example: TraderTweaker.addTrader("yourmodid:players_mom", TraderObject)

* **[Trader Object](Trader)**