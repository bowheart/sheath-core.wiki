Sheath allows us to import/export pieces, or fragments, of modules.

### Importing

Basically, if a module's visage is an object, we can ask Sheath to inject a property of that object. Let's take a quick example:

```javascript
sheath('weapons', function() {
	return {
		broadsword: 'a broadsword',
		knife: 'a knife'
	}
})

sheath('knight', 'weapons.broadsword', function(broadsword) {
	return 'A knight. Weapon: ' + broadsword
})
```

K. Let's break this down:

- We created a 'weapons' module whose visage is an object containing two properties, 'broadsword' and 'knife'.
- We created a 'knight' module who used the Fragment Accessor to grab the 'broadsword' property off the 'weapons' module.

The Fragment Accessor is just a character or character sequence that tells Sheath to look for a property on the given module. This is the '.' character by default. The Fragment Accessor works basically like JavaScript dot-notation (hence the dot default). This means it can be chained indefinitely, e.g.:

```javascript
sheath('knight', 'armory.weapons.swords.broadsword', ...)
```

would assume that there's an 'armory' module like so:

```javascript
sheath('armory', function() {
	return { weapons: { swords: { broadsword: ... } } }
})
```

### Exporting

As we already saw, exposing an object as a module's visage allows all properties of that object to be injected individually. But maybe we don't want our module's visage to be an object, yet still want the module to control a namespace. Enter `sheath.export()`:

```javascript
sheath('weapons', function() {
	sheath.export('broadsword', 'a broadsword')
	sheath.export('knife', 'a knife')
	
	return 'the weapons'
})
```

Exports do not work at all in the same way as a module's visage! Exports are not accessible from a module's visage, so in our example, just importing 'weapons' and then trying to access the 'broadsword' property will not work. Note as well that if a module defines an export and a visage property with the same key, the export will get precedence.

### sheath.fragmentAccessor()

The Fragment Accessor can be set via `sheath.fragmentAccessor()`.

```javascript
sheath.fragmentAccessor('->')

// Now to use it:
sheath('some-module', 'other-module->fragment', ...)
```

> Note: The Fragment Accessor can only be set in the Config Phase.

To disable fragments, simply set the Fragment Accessor to an empty string:

```javascript
sheath.fragmentAccessor('')
```

---

This concludes the harder stuff. Congratulations on making it this far, and welcome to the world of Sheath! You are now ready to take your place among the masters of the modular realm. Take a look at the [best practices](Best-Practices) if you wish, or head on over to the [method API](Method-API) and knock yourself out admiring the full documentation, or whatever people do there. Have fun getting crazy good at building modular applications. Happy coding!
