Let's delve a bit into Sheath's inner workings. Sheath's life has three phases: Config, Sync, and Async.

#### Config Phase

Sheath begins in the Config Phase. The Config Phase is when the page and all the initial scripts are loading. In the Config Phase, Sheath is quietly taking note of all module definitions and app configuration &ndash; none of the modules will actually be declared or defined in this phase. This is the only phase where you can define configuration for your app. See `sheath.config()` in the method api for a list of available configuration options. The Config Phase ends once the document is ready.

#### Sync Phase

As soon as the document is ready &ndash; once all of the DOM's initial resources have been loaded &ndash; the Sync Phase begins. In this phase, Sheath declares all the modules it found during the Config Phase. It will define all modules whose dependencies are met.

#### Async Phase

The Async Phase begins immediately after Sheath has declared all initially-loaded modules (and defined any whose dependencies were met). If no modules are defined before this point, Sheath will skip the Sync Phase.

At this point, Sheath will find all the module names that have been listed as dependencies of currently declared modules, but haven't been declared themselves. For each one, it will find the file name where that module is declared and request that file from the server &ndash; meaning it will create a script tag with that file name as the `src` attribute.

Now every time Sheath encounters a dependency that hasn't been declared Sheath fires off a request to fetch that module.

Wait! How does Sheath "find the file name"?

Sheath calls a module file name resolving function that is defined internally, but can be overridden. By default, this function will just tack '.js' onto the end of a module name. For example, Sheath would assume that a module called 'core' would live in a file called 'core.js', and so would output a script tag like so:

```html
<script src="core.js"></script>
```

So now we know a little about the initial Config Phase, the quick Sync Phase, and the ever-after Async Phase. Next let's start harnessing the power of [async loading.](Async-Loading)
