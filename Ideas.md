
##Inject simple monitor into existing websites
Use simple monitor ([https://www.npmjs.com/package/simple-monitor](https://www.npmjs.com/package/simple-monitor)) and automatically inject the appropriate commands into an existing node website. We could wrap the injected code with a monitore flag to easily enable/disable monitoring on any site.

###Extensions
* Filter monitor output down to relevant events
* Potential examples:
  * Database request took abnormal amount of time
  * Any exception
  * Enough accumulated errors to trigger an email to support staff
  * Extend project to allow user to specify function names to search for and log

