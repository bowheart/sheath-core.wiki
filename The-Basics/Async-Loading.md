Recall that Sheath's default module file name resolver just tacks '.js' onto the end of the module name. Suppose all our modules live in a `modules` folder. We don't want to have to prefix all our module names with `'modules/'`. Let's override the default file name resolver:

```javascript
sheath.asyncResolver(function(name) {
	return 'modules/' + name + '.js'
})
```

Yep. To override the module file name resolver, we call `sheath.asyncResolver()` and pass a function that accepts the module name as a parameter and returns the file name. In this example, a 'core' module would live in 'modules/core.js'.

## The Next Step

We can beef up the `asyncResolver` as much as we want. Remember also that we have complete control over our module names. Let's say that we have a naming convention, "all model module names should be in PascalCase." Let's say also that all model files are inside a `models` folder. This calls for a more intelligent `asyncResolver`:

```javascript
sheath.asyncResolver(function(name) {
	return name[0] === name[0].toUpperCase()
		? 'models/' + name + '.js'
		: 'modules/' + name + '.js'
})
```

> Note: The asyncResolver can only be modified during Sheath's Config Phase (before the document is ready).

## Hmm. I'll pass.

To disable async loading, run:

```javascript
sheath.async(false)
```

As with all of Sheath's configuration functions, `sheath.async()` must be set during the Config Phase &ndash; i.e. in one of the initially-loaded files. With async loading disabled, Sheath will leave it up to you to ensure that all module files are loaded. Beware of hang!

## Let's Review

Modules are legit.

A module is just a packet of code with a purpose.

Every module has the basic life cycle: declaration -> waiting on dependencies -> definition -> visage stored -> visage injected into dependents.

The `sheath()` function is used to declare/define a module.

Sheath's life cycle consists of the Config Phase -> document ready -> Sync Phase -> all initial modules declared -> Async Phase.

We can use `sheath.asyncResolver()` to override the default module file name resolver.

We can turn lazy-loading on/off with `sheath.async()`.

Awesome. Wait, no, [what's hang?](Hang)
