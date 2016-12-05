Consider this statement:

```javascript
var dagger = 'a dagger'
```

A simple JavaScript assignment. Let's do the same thing using a module.

```javascript
sheath('dagger', function() {
	return 'a dagger'
})
```

Simple as that. Let's break down what happened here:

- We *declared* a module named 'dagger'.
- Sheath called our function. This *defined* our module.
- We exposed the string 'a dagger' as our module's *visage*. The visage is the public face of our module &ndash; it's what will get injected into dependents.

I'm sure you've noticed that, although the modular code reads well, the first example reads better. Simpler is always better, right? It may be simpler in this example, but in the long run sheathing our dagger will be much simpler, not to mention cleaner and more flexible. Here's why:

- It keeps the global namespace clean! The module definition function creates a mandatory closure around all modules. This keeps stuff off the global scope.

- It's asynchronous. You don't have to keep track of your code's runtime execution order. This is a layer of abstraction for you! If you ever need your dagger module, simply list it as a dependency and Sheath will ensure that it's defined for you. More on that in the next section.

- It scales beautifully. Long statements and complex logic hardly affect the readability of the code. Let's look at our examples with a little more complexity:

```javascript
var article = 'a'
var separator = ' '
var noun = 'dagger'
var dagger = article + separator + noun
```

```javascript
sheath('dagger', function() {
	var article = 'a'
	var separator = ' '
	var noun = 'dagger'
	return article + separator + noun
})
```

In the first example, it isn't straightforward at all which parts of the code are needed by the rest of our application. On the other hand, the modular code reads just about exactly the same as it did before. We know that we're defining a dagger, and that's all that matters. All the logic that determines what our dagger looks like is kept *private* -- hidden from the rest of the application. This detail-hiding becomes imperative in large applications.

So now we know how to declare/define a module, including how to expose our module's visage via the definition function's `return` statement. Next let's look at [dependency injection.](Dependency-Injection)
