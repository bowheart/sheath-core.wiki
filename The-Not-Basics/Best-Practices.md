Best practices are a touchy subject. These are really all up to you to decide. But I'll give some things I've learned from my experience building modular applications.

#### Structure is important

Sheath has utilities for inspecting your dependency graph. Use them! Find a system that works. Every application will have an 'app' and a 'core' module or set of modules. This is just how dependency injection works; there must be a module that is required by no other modules, and a module that requires no other modules. Otherwise you'll have a circular dependency. Core requires no other modules &ndash; it contains basic functionality used by the rest of the application. App is required by no other modules &ndash; it takes the application-specific modules and uses them to kick-start the application. This gives a module graph with this basic form:

```
     O app
    /|\
   O O O application-specific modules
    \|/
     O core
```

#### Use lots of modules

Sheath is full of highly-optimized code. Most of its algorithms are simple lookups &ndash; O(1) time. As such, creating new modules is a very cheap process. Don't feel bad about breaking even small tasks into lots of even smaller pieces and turning each into its own module.

#### Once a module is defined, it's defined

Yes, technically if a module exposes an object (including an array or a function), another module can require that module and then modify it. Don't do it. Consider using [Object.freeze()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze) or [Object.seal()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/seal) to keep from doing this.

#### Lazy-load sparingly

Lazy-loading is an awesome tool to have ready access to. As such, it can be very easy to abuse. Don't lazy-load scripts that you'll need up-front. Use it to load functionality that the user won't need right away, or to load extra features that the user specifically requests.

#### Naming conventions

This one really goes without saying. An application can become unwieldy really fast without standards. Come up with naming conventions such as "all models should be PascalCase." These are arbitrary. It doesn't matter what your naming conventions are, but a standard will make your app more predictable. This allows you to implement lazy-loading based on a module's name. This also prevents hang.
