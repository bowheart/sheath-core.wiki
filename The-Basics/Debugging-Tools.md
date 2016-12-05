Sheath tries to be as helpful as possible in helping you to avoid hang. Sheath will output helpful warnings to the console when:

- An attempt to fetch an undeclared module asynchronously fails.
- A file fetched asynchronously doesn't contain the requested module.
- A circular dependency is detected. Sheath will give you the names of all the modules in the circle.

Additionally, Sheath provides these methods for debugging:

### sheath.phase()

This will return the life phase that Sheath is currently in. Use this to familiarize yourself with Sheath's life cycle. Example:

```javascript

```
