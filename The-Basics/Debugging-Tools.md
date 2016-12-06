Sheath has several advanced debugging and analysis tools ready for use. The automated tools are disabled by default as they can impact your app's performance and shouldn't be used in production. Let's enable them:

```javascript
sheath.devMode(true)
```

> Note: devMode can only be enabled/disabled during Sheath's Config Phase.

When devMode is on, Sheath tries to be as helpful as possible in helping you to avoid hang. Sheath will output helpful warnings to the console when:

- An attempt to fetch an undeclared module asynchronously fails.
- A file fetched asynchronously doesn't contain the requested module.
- Lazy-loading is disabled and Sheath detects undeclared dependencies at the end of the Sync Phase.
- A circular dependency is detected. Sheath will give you a nice little diagram detailing the circle.

If you know much about dependency graphs, you know that circular dependency detection is at least an O(n) algorithm. Sheath has a few of those, but it never runs them more than once. To be useful, this must run every time a new module is declared. You can see why this is not recommended for production code.

Additionally, Sheath provides the following methods for debugging:

> Note: since these are not automated, they are available outside of devMode.

### sheath.phase()

This will return the life phase that Sheath is currently in. Use this to familiarize yourself with Sheath's life cycle. Example:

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
