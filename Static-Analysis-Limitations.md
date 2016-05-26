* Can't detect when on() occurs during runtime
  * Useful to correctly order log callbacks in the actual execution order
  * Node.js will execute all callbacks of an event in the order they were registered with the listener through on() (XXX: make sure this is actually true)
* once()
  * Callbacks registered with once() are only executed on the next trigger of the corresponding event
  * Problem: you can call once() multiple times to force the event to trigger the same callback multiple times, but not every time
    * Enables more complex callback behavior, but how commonly used is this in practice?

