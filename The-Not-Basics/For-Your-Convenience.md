Sheath provides utilities for easily creating common types of modules.

### sheath.model()

Facilitates creation of raw JavaScript "classes" with inheritance. See the [method api](Method-API) for full documentation and examples. [[Prototypes are clean by default]]

Example:

```javascript
var Warrior = sheath.model({
	toString: function() {
		return 'a Warrior'
	}
})

var Ninja = sheath.model(Warrior, {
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
var ModelBase = sheath.model({
	toString: function() {
		return 'I am a custom model'
	}
})

sheath.baseModel(ModelBase)

var Marine = sheath.model({
	init: function() {}
})
```

### sheath.object()

Facilitates creation of JavaScript objects with inherited prototypes. See the [method api](Method-API) for full documentation and examples. [[Prototypes are clean by default]]

Example:

```javascript
var weapon = sheath.object({
	damage: 10
})

var scimitar = sheath.object(weapon, {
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

var katar = sheath.object({ // no need to pass the parent to sheath.object()
	info: function() {
		return this + ': a katar'
	}
})

katar.info() // <- I am a custom object: a katar
```
