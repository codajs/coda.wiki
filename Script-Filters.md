## Description

In order to enable partial script re-evaluation and provide a fallback mechanism for patching code on runtimes that do not support the `Debugger.setScriptSource` method provided by the debugging protocol, we need to allow scripts to be transformed before they are loaded by the run-time itself.

Allowing filters at this top level also allows us to do all kinds of interesting instrumentation.

## Interface

```js
function filter() {
  return new stream.Transform({
    // ...
  });
}
```