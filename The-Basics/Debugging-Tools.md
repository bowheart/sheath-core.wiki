Sheath has several advanced debugging and analysis tools ready for use. The automated tools are disabled by default as they can impact our app's performance and shouldn't be used in production. Let's enable them:

```javascript
sheath.devMode(true)
```

> Note: devMode can only be enabled/disabled during Sheath's Config Phase.

When devMode is on, Sheath tries to be as helpful as possible with detecting and avoiding hang. Sheath will output helpful warnings to the console when:

- An attempt to fetch an undeclared module asynchronously fails.
- A file fetched asynchronously doesn't contain the requested module.
- Lazy-loading is disabled and Sheath detects undeclared dependencies at the end of the Sync Phase.
- A circular dependency is detected. Sheath will give you a nice little diagram detailing the circle.

> Tip: Don't use devMode in production. If you know much about dependency graphs, you know that circular dependency detection is at least an O(n) algorithm. Sheath has a few of those, but it tries never to run them more than once. To be useful, this must run every time a new module is declared. You can see why this is not recommended for production code.

Additionally, Sheath provides the following methods for debugging:

> Note: Since these are not automated, they are available outside of devMode.

### sheath.dependents()

Returns a map of modules -> dependents. When you declare a module, you basically declare a module -> dependecies mapping. This just gives you the reverse.

Example output:

```javascript
{
	"a-module": ["a-dependent", "another-dependent"]
}
```

### sheath.graph()

Coming soon -- This will give an awesome visual of your dependency graph.

### sheath.missing()

Returns the modules that Sheath is waiting on. These are modules that have been listed as dependencies of other modules, but have never been declared themselves (resulting in hang). Call this from the console when you suspect the app is hanging. The return value is a list of objects. Each object contains a name property and a dependents array, telling you the name of the missing module and which modules require it.

Example output:

```javascript
[
	{name: 'a-missing-module', dependents: ['a-dependent', 'another-dependent']}
]
```

### sheath.phase()

This will return the life phase that Sheath is currently in. Use this to familiarize yourself with Sheath's life cycle.

Example:

```javascript
sheath.phase() // <- 'config'

sheath('a-module', function() {
	sheath.phase() // <- 'sync'
})

sheath.phase() // <- 'config'

// in some lazy-loaded file:
sheath.phase() // <- 'async'

sheath('lazy-loaded-module', function() {
	sheath.phase() // <- 'async'
})
```

### sheath.run()

For your testing and prototyping pleasure. Use this to run some arbitrary code leveraging Sheath's dependency injection without creating a module. See the [method API](Method-API) for full documentation.

Example:

```javascript
sheath.run(['dirk', 'axe'], function(dirk, axe) {
	console.log('dirk.attack()', dirk.attack())
	console.log('axe.attack()', axe.attack())
})
```

---

Alright, then. Now we know how to conquer hang by turning devMode on. We can also analyze our app's modular awesomeness. We're now fully equipped to defeat the evil emperor.

This concludes the basics. If you want to continue on and harness all the power Sheath has to offer, then let's cover [the not so basics.](For-Your-Convenience)
