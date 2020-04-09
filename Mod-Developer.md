First, add this mod as a dependency. 

```
repositories {
        [...]
	maven { url 'https://jitpack.io' }
}

dependencies {
	[...]

	modImplementation "io.github.Linguardium:WanderingTradesmen:${project.tradesment_version}"
	include "io.github.Linguardium:WanderingTradesmen:${project.tradesment_version}"
}
```

Next, make a LibCD tweaker script and place it in resources/data/<yourmodid>/tweakers/
Understand that LibCD supports more languages than just javascript, but for this demonstration we will use javascript:

```javascript

var TraderTweaker = libcd.require("Tradesmen.TraderTweaker");

TraderTweaker.addTrader(<trader_id>,<trader_name>, <trader_texture>, <trader_animal>,
    [

        TraderTweaker.makeTrade(<itemid>,<price>,<count>,<max_trades>,<experience>)
    ]
    [
        <rare trades>
    ]);

```