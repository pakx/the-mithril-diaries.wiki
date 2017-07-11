# Dragula

![Dragula Logo](images/dragula-logo.png "Dragula Logo")

This is part of a [series of articles](Home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This is not a basic Mithril tutorial -- for that please see this excellent [introduction](https://mithril.js.org/index.html#introduction).

This specific article explores using [Dragula](https://github.com/bevacqua/dragula/) as a drag-and-drop library for Mithril [Drag-and-Drop](Drag-and-Drop). We'll be building on our [Basic Mithril App Structure](Basic-Mithril-App-Structure), so please read that article if you haven't already.

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
- [Drag-and-Drop Strategy](#drag-and-drop-strategy)
- [Gallery 1: basic](#gallery-1-basic)
- [Gallery 2: keeping `model` in sync](#gallery-2-keeping-model-in-sync)
- [Gallery 3: configuring a toolbar](#gallery-3-configuring-a-toolbar)

## Introduction

[Dragula](https://github.com/bevacqua/dragula/) is another one of those random finds: search the interwebz for javascript drag-drop libraries, narrow results down to a few, look at Dragula first, be thoroughly impressed by its official demo.

In fact, let's pause right here and look at that [demo](https://bevacqua.github.io/dragula/)!

Dragula documentation consists of the Readme at its [github repo](https://github.com/bevacqua/dragula/).

Like other drag-and-drop libraries Dragula works by being given actual DOM elements whose drag/drop to manage -- once initialized it takes care of the litany of aspects mentioned [here](Drag-and-Drop#drag-and-drop-strategy), and notifies us when the drag/drop operation completes.

Dragula has a [React wrapper](https://github.com/bevacqua/react-dragula), whose [usage example](https://github.com/bevacqua/react-dragula#example) is essentially this:

```javascript
// React code:
  componentDidMount: function () {
    var container = React.findDOMNode(this);
    dragula([container]);
  }
```

That is, once the vdom system has created and mounted DOM nodes, hand them off to Dragula. This is the approach we'll take.

## Drag-and-Drop Strategy

As mentioned above Dragula, like other drag-and-drop libraries, works by managing actual DOM nodes. Thus we'll have our drag-and-drop setup code in `oncreate`. Basic setup is just a single line:

```javascript
    var drake = dragula([containers], {options})
```

The object returned to from a `dragula(...)` call is called a "drake" (cute!), which exposes properties for additional control.

![Properties of `dragula()`-returned drake](images/drake-properties.png "Properties of `dragula()`-returned drake")

See that `drake.on(type, listener)`? That's how we get all sorts of interesting information about a drag operation. Docs [here](https://github.com/bevacqua/dragula#drakeon-events).

## Gallery 1: basic

As a first demo let's look at basic Dragula drag/drop. Dragula's default behavior is to make drag-drop-able all immediate children of the array-of-containers passed into its `dragula([containers], ...)` call. By default these children may be drag-dropped at will within and among containers -- which means we get a lot of functionality right out the box.

To set things up we'll need to include Dragula's javascript code + its CSS, both of which we'll link to from a CDN. Here's `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>mithril + dragula: gallery-1</title>
    <script
        src="https://cdnjs.cloudflare.com/ajax/libs/mithril/1.1.1/mithril.min.js"></script>
    <script
        src="https://cdnjs.cloudflare.com/ajax/libs/dragula/3.7.2/dragula.min.js"></script>
    <link rel="stylesheet" type="text/css"
        href="https://cdnjs.cloudflare.com/ajax/libs/dragula/3.7.2/dragula.min.css">
    <link rel="stylesheet" type="text/css" href="app.css">
</head>
<body>
    <script src="app.js"></script>
</body>
</html>
```

We'll set up a model with 2 lists -- one of numbers, one of alphabets:

```javascript
	var model = {
            listNum: [1,2,3,4,5]
            , listAlpha: ["A","B","C","D"]
        }
```

Render them:

```javascript
// ...
        , view: function() {
            console.log("view() " + Date.now())
            return m(".app"
                , vwDragList(model.listNum)
                , vwDragList(model.listAlpha)
            )
        }
```

And wire up Dragula:

```javascript
// ...
        oncreate: function(vnode) {
            var containers = [
                    vnode.dom.children[0]
                    , vnode.dom.children[1]
                ]
            dragula(containers)
        }
// ...
```

That's all it takes to get fully functional drag/drop within and between containers. We don't need even to capture a drake reference.

We'll see that that `view`::`console.log ... Date.now()` writes out just the once, meaning `view()` isn't called during drag-drop. That makes sense because we haven't ourselves created any drag/drop-related event handlers that could trigger redraws, and Mithril is unaware of any that Dragula attaches.

A point about app-structure -- this example creates `model` in situ, has a simple `view()` function and no `actions`, true, but note that the parts we do have are still separate.

Here's a Flems of [Gallery 1](https://goo.gl/XbPt74)
<br/>Here's the [src](https://github.com/pakx/the-mithril-diaries/tree/master/src/drag-and-drop/dragula/gallery-1-basic)

## Gallery 2: keeping `model` in sync

In this demo we'll start with the same two lists as in the previous one, then register a "drop" event listener ...

```javascript
// ...
                dragula(containers)
                    .on("drop", actions.syncModelOnDrop)
```

... and use information it provides to keep our model in sync. Here too we don't capture a drake reference because we don't do anything with it after initial setup.

Notice that drag/drop is processed just like any other UI event: there's a call into `actions` → which modifies `model` → which is rendered by `view`.

Here's a Flems of [Gallery 2](https://goo.gl/iHGCjg)
<br/>Here's the [src](https://github.com/pakx/the-mithril-diaries/tree/master/src/drag-and-drop/dragula/gallery-2-sync-model)

## Gallery 3: configuring a toolbar

Here we look at a more real-world-ish scenario: configuring a toolbar with buttons. This demo is entirely unnecessary, is here for entertainment, and for needing no explanation is presented here as a fait accompli.

...

OK, actually, a few notes:

- the app structure follows our general pattern, except `view()` is generated via a `createView(model, actions)` function than the IFFE construct we've been using thus far. This is because some of the ui-behavior-handling code is verbose enough to offload to a separate object, mostly to keep view functions uncluttered. This separate object is called a "view-manager" and is wired up as follows:

    ```javascript
    function createView(mdl, acts) {
        var viewMgr = createViewManager(mdl, acts)

        function view(model, actions) {...}
        
        // more view functions ...

        return view
    }
    ```

    ("View-helper" is another term for this object, except I prefer "manager". Cue joke that if you don't know what to do with somebody make that person a manager.)

    That `createViewManager()` takes the same arguments as `createView()` is a strong indicator that ceteris paribus its code could be merged into `createView()`. It could also be merged with `actions`, except it has view-concern code dealing with `document.body`, etc.
    
    Thus in this example we take a middle path: `viewMgr` encapsulates view-behavior, but also modifies `model.viewstate` directly. Consequently `actions` exposes fewer methods, such as `onDlgOK()` which in a real app potentially affect non-viewstate portions of `model`.

    If we used a module system, such as ES6 modules, our code layout would be different but we'd still have the usual suspects: model, view, viewManager, actions, etc.

- we make 2 `dragula()` calls: one to manage the config dialog being dragged around by its titlebar, another to manage toolbuttons dragged onto or off the toolbar. This time we do store drake references (in `model.viewstate`) for later use.

- we show a "puff-of-smoke" animation for toolbuttons dragged out of the toolbar. In our case this is only for visual theatrics and is unrelated to subsequent app behavior, so notice that `createViewManager::puffAt()` effects this by mucking directly with the DOM than by [vanimation](). Chalk it up to pragmatism over purity.

    Also, while I *want* to do that puff-animation programatically, perhaps like so:

    ```javascript
    function puffAt(xy) {
        var elem = document.createElement("div")
        // ... set props, append to body, then:
        animatePuff(elem, 0)

        function animatePuff(puff, frameIdx) {
            // Adapted from: http://jsfiddle.net/Y7Ek4/22/
            if (frameIdx++ < 5) {
                puff.style.backgroundPosition = "0 " + (frameIdx * -32) + "px"
                setTimeout(animatePuff.bind(null, puff, frameIdx), 80)
            } else {
                document.body.removeChild(puff)
            }
        }
    }
    ```

    ... or even with SVG, it's less exciting but far simpler to effect that with a CSS animation as in the example.

Here's a Flems of [Gallery 3](http://yep.it/mnljfo)
<br/>Here's the [src](https://github.com/pakx/the-mithril-diaries/tree/master/src/drag-and-drop/dragula/gallery-3-configuring-a-toolbar)
