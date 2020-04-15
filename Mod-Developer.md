First, add this mod as a dependency. 
(normally in your build.gradle file)

```
repositories {
        [...]
	maven { url 'https://jitpack.io' }
}

dependencies {
	[...]

	modImplementation "io.github.Linguardium:WanderingTradesmen:${project.tradesmen_version}"
	include "io.github.Linguardium:WanderingTradesmen:${project.tradesmen_version}"
}
```

then in your gradle.properties file
```
tradesmen_version = VERSION
```

VERSION is the current version as seen here [GitHub Releases](https://github.com/Linguardium/WanderingTradesmen/releases)

Now, just make a LibCD [Tweaker Script](Tweaker-Script) to generate your traders!
