Implementation of the `Observer` and `Update Method` patterns

Using javafx's `Timeline` class, it updates all subscribed objects once every `1/framerate` seconds

It is unclear how precise this is, but it works well enough when I don't have the luxury of a built-in solution

To avoid a `ConcurrentModificationException`, it iterates over a copy of the `Set` with the objects to update
