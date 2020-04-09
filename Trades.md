### **Trades:**

```javascript
var TraderTweaker = libcd.require("Tradesmen.TraderTweaker");
```
```javascript
var trade = TraderTweaker.makeTrade(item,price,count,maxUses,experience);
var trade = TraderTweaker.makeTrade(item,price,maxUses,experience);
var trade = TraderTweaker.makeTrade().item("minecraft:dirt@64").price(["minecraft:cobblestone","minecraft:sand"]).maxUses(4);
var trade = TraderTweaker.makeTrade().item("minecraft:dirt").count(64).price("minecraft:emerald").maxUses(4);
var trade = TraderTweaker.makeTrade().item("minecraft:dirt@64").price(1).maxUses(4);

```
* **item** - the item to trade in the format of "namespace:itemid@numberofitems"
* **price** - how many emeralds to charge or an array of 1 or 2 items to charge. see **item** above for format
* **count** - how many items to give (optional, defaults to 1. Can be included in the **item** entry above.
* **maxUses** - how many times to trade before locking the trade. (optional, defaults to 1)
* **experience** - how much experience to give the player (optional, defaults to 1)
