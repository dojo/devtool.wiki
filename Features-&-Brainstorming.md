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

### A sidebar in the Elements Panel

We can show a custom sidebar (`chrome.devtools.panels.elements.createSidebarPane`) in the Elements Panel so that when you inspect an element (in the built-in Elements Panel), a sidebar can show you extra properties on that element. This may be redundant with a Widget Inspector however.


### How to profile Dojo 2 core modules?

Right now, in the diagnostics package, notice (using the `Router` as an example) - it's not like we copied and pasted all of router, and then annotated it with profiling functions, but rather, it 'wraps' the original `Router` (straight from node_modules) and hooks into the lifecycle functions, and then emits the necessary profiling stuff. We _don't_ want to do that anymore, but rather, we want to rely on on a technique like this:

```js
function render() {
  emit('start render')
  doTheRender()
  emit('end render')
}
```

We need to use webpack to remove 'dead code', e.g. profiling code for dev builds.
