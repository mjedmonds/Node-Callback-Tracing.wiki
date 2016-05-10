* detect emits() and corresponding events (e.g. emit('event'))
* register all possible callbacks triggered by an event
  * must include registrations with on() and once() (must have some logging with once(), must handle when a listener is unregistered before its called)