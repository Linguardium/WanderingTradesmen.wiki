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

Make sure you include autoconfig1u [here](https://shedaniel.gitbook.io/cloth-config/auto-config/setup-with-gradle) or [here](https://www.curseforge.com/minecraft/mc-mods/auto-config-updated-api) and [LibCD](https://www.curseforge.com/minecraft/mc-mods/libcd)

Now, just make a LibCD [Tweaker Script](Tweaker-Script) to generate your traders!
