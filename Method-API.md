### sheath()

Signature:
```javascript
sheath(name : string, dependencies : string|array, definition : function)
```
Overloads:
```javascript
sheath(name : string, definition : function)
```

This is how you declare/define a module.

Arguments:

**name** : string &ndash; *required* &ndash; This module's name. Used to identify this module for dependents and async loading. Can be any arbitrary string, e.g. `'my-module'` or `'namespace::submodule'`. You get to decide your naming conventions.

**dependencies** : string|array &ndash; *optional* &ndash; The dependency or dependencies of this module given as a string or list of strings that match the names of other modules you've created or will create.

**definition** : function &ndash; *required* &ndash; A function that encapsulates this module's definition. Once all dependencies of this module have been loaded, this function will be called and passed the loaded dependencies in order as they appeared in the dependencies list.

Example:

```javascript
sheath('Weapon', function() {
	return class Weapon {
		get damage() {
			return this._damage || 0
		}
	}
})
```

```javascript
sheath('Sword', 'Weapon', function(Weapon) {
	return class Sword extends Weapon {
		_damage: 10
	}
})
```


### sheath.asyncResolver()

Signature:
```javascript
sheath.asyncResolver(newResolver : function)
```

The default async filename resolver
This defines a mapping of module names to file paths.
When the module loader is in async mode, it will call this function to get the value of each async script's `src` attribute.
It will pass the module's name (e.g. `core`) and expect the file path to that module's location on the server (e.g. `modules/core/core.js`).

#### How do I implement it?

Define a function that takes a string and returns a string. Pass that function to `sheath.asyncResolver()`:

```javascript
// Take a module name (e.g. 'food.Pizza') and find the file path (e.g. 'modules/food/models/Pizza.js')
sheath.asyncResolver(function(name) {
	var nodes = name.split('.')
	var file = nodes.pop() // get 'Pizza' from 'food.Pizza'
	return 'modules/' + nodes.join('/') + '/' + (file[0].toLowerCase() !== file[0] ? 'models/' : '') + file + '.js'
})
```


### sheath.waitingOn()

A debugging utility.
Call this from the console if you suspect the app is hanging.
It will tell you the names of all the modules the app is waiting on &ndash; the modules that have been listed as dependencies, but never declared.
Look through them and see if any shouldn't be there.
If they all look right, you probably have a circular dependency.
