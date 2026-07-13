**Extends `Group`**

Its children represent what is shown on screen

Children:

- [[UI]]
- Level container (Group)
	- [[TileGrid]]
	- HashSet of [[Enemy|enemies]]
	- [[Player]]
	- HashSet of [[RoomTransition|room transitions]]

Level container is offset downward to leave space for the UI

Its main functionality is to unload the current level and load the next level according to a [[Level]]'s [[LevelData]]
