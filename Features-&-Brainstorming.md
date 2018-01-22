---

Moving the contents of this Wiki page over to: https://github.com/dojo/devtool/issues/4

---

### What should the extension do?

- Widget inspector (view the widget tree and edit properties)
- Rendering monitor (see which widgets render, and when)
- Stores Inspector (view and edit stores, time travel)

### What should the extension _not_ do?

- Diagnostic logging/event log
- Stuff which DevTools can do itself

### Other thoughts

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

### Browser Actions

Those small icons next to the address bar, those are the page actions icons. At least Vue and React DevTools currently highlight their icons when you land on a Vue/React page, this indicates to the user that the page is inspectable. It would be useful for Dojo DevTools to do something similar. When you click on this icon, we can also show a useful message to the user. React DevTools shows:

> This page is using the development build of React. 🚧
> Note that the development build is not suitable for production. 
> Make sure to use the production build before deployment.
> Open the developer tools, and the React tab will appear to the right.

### Message passing

https://github.com/facebook/react-devtools/tree/master/shells/webextension/src

### Other thoughts

- branding
    + Would be useful, logo, UX
- New debug package `import log from '@dojo/debug'`
    + It can adopt a google analytics style technique where it pushes stuff into an array which can be collected by the extension when ready
    + Dojo 2 Modules like widget-core, i18n etc can `import log from '@dojo/debug'` and log various event messages, however, this is better suited for the Console Panel (and use console grouping to make it look nicer)
    + Where should emitted events go?
        * Debug logs = console panel
        * Performance timing info = Performance Panel with performance.mark
        * Contextual info (like VDOM structure) - can go into a __window.dojo_devtool_debug__ array which is collected by the extension and presented within the custom panel
- Emitting data from core Dojo packages
    + Can use https://github.com/dojo/core/blob/master/docs/has.md to remove uneeded function calls
- Other debugging clients. We could support, for example, automation tooling to extract the same diagnostic and profiling messaging which the DevTools extension would normally pick up. Functional tests could hook into these and display output on test failures
