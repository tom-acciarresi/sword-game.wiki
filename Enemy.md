**Extends [[Character2D]]**

Y Sorting works through the `setViewOrder(-getPosition().y())` method call

Implements the `Type Object` pattern to have potentially infinite enemies without infinite subclasses

Its stats and appearance change based on [[EnemyData]]

By default it just picks a random direction and moves back and forth, going the other way upon hitting a wall

It could be improved by having classes that represent **enemy AI/Strategy** so its behavior would also change
