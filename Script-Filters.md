## Description

In order to enable partial script re-evaluation and provide a fallback mechanism for patching code on runtimes that do not support the `Debugger.setScriptSource` method provided by the debugging protocol, we need to allow scripts to be transformed before they are loaded by the runtime itself.

For Node.js we can just hijack `require`, for browsers its not that easy and we need to proxy all requests in order to run filters on scripts before they are served.

