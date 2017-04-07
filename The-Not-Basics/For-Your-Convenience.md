Sheath provides utilities for easily creating common types of modules. These are just overviews. See the [method api](Method-API) for full documentation and examples.

### sheath.const()

A getter/setter for universal constants &ndash; immutable values that the entire application should have access to. These can be set and used anywhere, in all phases of Sheath's life cycle.

Example:

```javascript
sheath.const('version', '1.0.0')

sheath.const('version') // <- '1.0.0'
```

This is a more flexible alternative to creating a 'constants' module (though you can do that too) e.g.:

```javascript
sheath('constants', function() {
	return {version: '1.0.0'}
})
```

`sheath.const()` ignores Sheath's life cycle and acts as a simple container for global variables. This keeps the global scope clean!

### sheath.model()

Facilitates creation of raw JavaScript "classes" with inheritance. Can only be used after the Config Phase. [[Prototypes are clean by default]]

Example:

```javascript
var Warrior = sheath.model({
	toString: function() {
		return 'a Warrior'
	}
})

var Ninja = sheath.model(Warrior, { // the parent constructor is the optional first parameter of sheath.model()
	init: function() {
		console.log('I am ' + this)
	}
})

new Ninja() // <- logs to the console: 'I am a Warrior'
```

> Note: Sheath aims to work alongside your MVC framework, not replace it. Use this when you need additional, more simplistic state storage. It is ideal for storing view state and any other temporary (non-persistent) data. But, of course, you can do what you want.

### sheath.baseModel()

Set the default parent model. Can only be set in the Config Phase. When this is set, all models created via `sheath.model()` will have this as their parent prototype unless specified otherwise.

Example:

```javascript
sheath.baseModel({
	toString: function() {
		return 'I am a custom model'
	}
})

// in some module:
var Marine = sheath.model({ // no need to pass the default parent
	init: function() {
		console.log(this + ': a Marine')
	}
})

new Marine() // <- logs to the console: 'I am a custom model: a Marine'
```

### sheath.object()

Facilitates creation of JavaScript objects with inherited prototypes. Can only be used after the Config Phase. [[Prototypes are clean by default]]

Example:

```javascript
var weapon = sheath.object({
	damage: 10
})

var scimitar = sheath.object(weapon, { // the parent object is the optional first parameter of sheath.object()
	speed: 22
})

scimitar.damage // <- 10
```

### sheath.baseObject()

Set the default parent prototype. Can only be set in the Config Phase. When this is set, all objects created via `sheath.object()` will have this as their parent prototype unless specified otherwise.

Example:

```javascript
sheath.baseObject({
	toString: function() {
		return 'I am a custom object'
	}
})

// in some module:
var katar = sheath.object({ // no need to pass the default parent
	info: function() {
		return this + ': a katar'
	}
})

katar.info() // <- I am a custom object: a katar
```

### sheath.store()

Create a simple data-store on an array. Exposes all non-mutating methods of `Array.prototype`, integrating in any custom properties you define. If es6 is available, returns an iterable object so `for .. of` and `[...obj]` syntaxes are a go.

Example:

```javascript
sheath('users', function() {
	var store = []
	return sheath.store(store, {
		add: function(name) {
			store.push({name: name})
		}
	})
})

sheath('usersView', 'users', function(users) {
	users.forEach(function(user) {
		document.write(user.name)
	})
	users.push('Bill') // <- Throws TypeError: users.push is not a function
})
```

---

Good? Good. We've got one more sweet feature to cover. Let's take a look at [fragments.](Fragments)
