So we have this awesome dependency-injection system. Now what happens if the module we list as a dependency is never defined?

Enter hang.

Hang means nothing. Or, rather, hang means that Sheath is doing nothing. It's waiting for a module (dependency) to be defined and, since it's meant to work in an asynchronous environment, it will just wait and wait for that module. With lazy-loading enabled, Sheath will attempt to fetch the module asynchronously. But what if the file doesn't exist, or the module wasn't actually in that file? Sheath can't just call your module definition function minus a dependency &ndash; that would be like breaking a promise. So Sheath does...nothing.

What causes it?

1. A module requiring a non-existent module. The non-existent module is either never declared or not getting loaded.
2. A circular dependency. These are easy to avoid, but sometimes tricky to spot. These are usually solved by keeping strictly to the Single Responsibility Principle; separate the functionality that both modules need into a separate module that both require.

So how do I debug it?

[I'm glad you asked.](Debugging-Tools)
