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
Now, just make a LibCD [Tweaker Script](Tweaker Script) to generate your traders!
