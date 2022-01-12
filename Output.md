## Output

The entire project uses the logging functiosn in ``out.js``, so you should too. This way it's very easy to reroute or access the output of the instance. To include the logging functions in an addon or a converter, simply use:
```js
const { log, warn, error } = require("../../out");
```

For closedHAB not to crash on every error, make sure to add an error handler whenever something could go wrong:
```js
try {
  // dubious code goes here
}
catch (e) {
  error(`ADDON_NAME: Failed: ${e}`);
}

// Promise-based
doSomething()
  .then(_ => console.log("success!"));
  .catch(e => error(`ADDON_NAME: Failed: ${e}`));

// Event-based
listener.on("error", e => error(`ADDON_NAME: Failed: ${e}`));
```