_Asynchronously_ loads all resources into memory before the application starts

Provides

- All icons and sprites
	- [[Launcher]] icon
	- [[Tile]] sprites
	- [[Character2D]] animations
- `Font`s
- [[LevelData]]

One of the first classes to be executed since many of the others rely on assets that this class provides

It's a bit bulky so splitting it into smaller chunks could be useful

It would be even better if there was a way to more tightly couple a reference to a file on the filesystem inside of a java class, instead of relying on the filenames matching
