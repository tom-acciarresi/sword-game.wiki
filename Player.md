**Extends [[Character2D]]**

Y Sorting works through the `setViewOrder(-getPosition().y())` method call

Is knocked back when it collides with enemies

When its health reaches zero, it's game over, man

Can attack enemies with its ***S W O R D***

Uses frame-based cooldowns for attacking and immunity frames

It would be much better if it used a simple **state machine** but I had to cut corners
