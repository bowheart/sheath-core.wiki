Recall our first module:

```javascript
sheath('dagger', function() {
	return 'a dagger'
})
```

This defines the 'dagger' module with no dependencies. Let's create another module that uses our dagger module:

```javascript
sheath('assassin', 'dagger', function(dagger) {
	return 'A deadly assassin. Weapon: ' + dagger
})
```

Let's break this one down:

- We declared a module named 'assassin' with one dependency, 'dagger'.
- Sheath ensured that the 'dagger' module was loaded before:
- Sheath called our function, passing ("injecting") the dagger module's visage as the first argument. This defined our module.
- We exposed a new string concatenated with the dagger module's visage as our module's visage.

Every module goes through this basic life cycle.

> Tip: A module can be anything! Feel free to wrap every model, component, utility function, etc in its own module.

To define a module with multiple dependencies, pass an array of module names:

```javascript
sheath('assassin', ['cloak', 'dagger'], function(cloak, dagger) {
	...
})
```

## Let's Review

- A *module* is just a piece of code that is agnostic (doesn't know or care who uses it) and has a purpose &ndash; [a single purpose](https://en.wikipedia.org/wiki/Single_responsibility_principle). A module's name should indicate that purpose. Modules are just a way to organize code.

- We use `sheath(name, definition)` to *declare* a module. A module declaration is like making a promise with Sheath that a module with `name` will be defined and usable by the rest of our application.

- When Sheath has loaded all of our module's dependencies, it calls our definition function, passing those dependencies in the order they were declared. This *defines* our module. A good modular application will house all code inside these definition functions. A module's definition can contain absolutely any code. All code in our module definition will be hidden from the rest of our application, except:

- The statement we return in our module definition function will become our module's *visage*, or public face. The visage is what will get passed to all of our module's dependents &ndash; other modules that list our module as a dependency.

So now we can define a module and inject it wherever we need it. Our code enjoys even greater readability now that every module explicitly states its dependencies. Our reflexes are feeling a little more like a spider's. This is all we need to start building awesome modular applications using Sheath. Now we'll dive a bit deeper by looking at [Sheath's life cycle.](The-Life-of-Sheath)
