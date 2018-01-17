- Gather requirements of what we think we want the final tool to look like
- Understand Chrome extensions and their constraints
- Evaluate other JS framework DevTools extensions
- Do we start over or build from existing?
- BUILD FLAGS FOR ENABLING DIAGONSTICS
- What features should we have?
    - https://github.com/dojo/devtool/issues/1
        - How can we achieve these?
    - Highlight widget on render
    - Widget inspector (like element inspector)
    - Profiling
    - Logging?
    - Pattern inspections? i.e., give users a grade based on certain criteria.
        - Render performance - C
    - Inspectable Dojo 2 apps without having change source code

Clean code patterns to address:

> setting up connections to the background page, all the things go through postMessage essentially right.
which means postMessage will just grow and grow full of some kind of switch or if/else to handle all the messages
how do we avoid that?
and similar on receiving the response on the content script side

Maybe `widget-core`, `dojo/routing` etc. can do this:

```js
window.postMessage({
  greeting: 'hello there!',
  source: 'my-devtools-extension'
}, '*');
```

Then DevTools can subscribe to that and act accordingly