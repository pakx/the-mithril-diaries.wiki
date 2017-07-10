# Model-Management with Meiosis

This is part of a [series of articles](Home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This is not a basic Mithril tutorial -- for that please see this excellent [introduction](https://mithril.js.org/index.html#introduction).

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
- [Basic Mithril App Structure](#basic-mithril-app-structure)
- [Adding Meiosis](#adding-meiosis)
- [Using `actions`](#using-actions)
- [Sample App](#sample-app)
- Odds-and-Ends
    - [Access `model` before `update(...)`](#access-model-before-update)
- [TLDR / Conclusion](#tldr--conclusion)

## Introduction

In prior articles in this series we've derived a [Basic Mithril App Structure](Basic-Mithril-App-Structure), and have looked at motivations for Meiosis (TODO: add link, foxdonut's "Meiosis" pattern). While Meiosis' own [documentation](https://github.com/foxdonut/meiosis/wiki) explores using it in various scenarios, in this article we'll look at using it with our basic app structure.

## Basic Mithril App Structure

As a reminder our basic app structure, detailed [here](Basic-Mithril-App-Structure), boils down to this:

```javascript
// Create separate model, actions, view
var model = createModel()               // model-object
    , actions = createActions(model)    // actions-object
    , view = function(){...}            // view-function

// Wire them together
m.mount(document.body, view(model, actions))
```

## Adding Meiosis

Adding Meiosis for model-management is straightforward, at least in the sense of adding the actual boilerplate lines of code. For how Meiosis works please see this prior article: (TODO: add link, foxdonut's "Meiosis" pattern), and this section in the Meiosis docs: [Quick Introduction to Streams](https://github.com/foxdonut/meiosis/wiki/Quick-Intro-to-Streams).

###### Code Listing: basic setup

```javascript
// Create separate model, actions, view + Meiosis boilerplate
var model = createModel()               // model-object
    , update = m.stream()               // stream of updates
    , models = m.stream.scan(           // stream of models
        function(mdl, mdlUpdate) {return mdlUpdate(mdl)}, model, update
    )
    , actions = createActions(update)   // actions-object
    , view = function(){...}            // view-function

// Wire them together
models.map(function(model) {m.render(document.body, view(model, actions))})
```

## Using `actions`

While without Meiosis `actions` closures over `model`, with Meiosis it closures over the `update` stream set up by Meiosis boilerplate. If a method `actions.onButtonClick()` needs to increment a property `model.clickCount`, here's how we'd do it:

```javascript
//...

function createActions(update) {
    return {
        onButtonClick : onButtonClick
        // more exported methods ...
    }
    function onButtonClick() {
        update(function(model) {
            model.clickCount += 1
            return model
        })
    }
    // more methods ...
}
```

## Sample App

Using Meiosis let's rebuild our sample app from Basic Mithril App Structure [putting it all together](Basic-Mithril-App-Structure#code-listing-putting-it-all-together): specifically, a sample app that displays a header, a footer, a _"Hello World"_ message, a button, and a count of the number of times the button is clicked. Clicking the button will also redisplay the message in caps.

Here's the HTML. Note the `http://.../stream.js` script reference.

###### Code Listing: HTML template
```html
<!--index.html-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width">
    <script src="https://unpkg.com/mithril/mithril.js"></script>
    <script src="https://unpkg.com/mithril@1.1.1/stream/stream.js"></script>
    <title>Model Management with Meiosis</title>
</head>
<body>
    <script src="app.js"></script>
</body>
</html>
```

And here's `app.js`:

###### Code Listing: Meiosis for model-management

```javascript
// app.js

window.addEventListener("DOMContentLoaded", main)

function main(){
    var model = createModel()
        , update = m.stream()
        , models = m.stream.scan(
            (mdl, mdlUpdate) => mdlUpdate(mdl), model, update
        )
        , actions = createActions(update)

    models.map(model => m.render(document.body, view(model, actions)))
}

function createModel() {
    return {
        msg: "Hello, world!"
        , clickCount: 0
    }
}

function createActions(update) {
    return {
        onButtonClick: onButtonClick
    }

    function onButtonClick() {
        update(function(model) {
            model.clickCount += 1 
            model.msg = model.msg.toUpperCase()
            return model
        })
    }
}

var view = (function() {

    function view(model, actions) {
        return vwApp(model, actions)
    }
  
    function vwApp(model, actions) {
        return m(".app"
            , vwHeader()
            , vwBody(model, actions)
            , vwFooter()
        )
    }

    function vwHeader() {
        return m(".header", "(HEADER)")
    }

    function vwBody(model, actions) {
        return m(".body"
            , m(".msg", model.msg)
            , m(".clickCount", model.clickCount)
            , m("button"
                , { onclick: actions.onButtonClick }
                , "Click Me"
            )
        )
    }

    function vwFooter() {
        return m(".footer", "(FOOTER)")
    }
    
    return view
})()
```

Notice that our basic app structure is still the same, we still have unidirectional data flow, and we gain fine-grain control over UI-rendering (because a VDOM build/diff happens only when we call `update`, and any redrawing happens via Meiosis-invoked `m.render()`)

For a Flems version of this example, see [here](https://goo.gl/XHVgCG)
For the src, see [here](https://github.com/pakx/the-mithril-diaries/tree/master/src/model-management-with-meiosis)

## Odds-and-Ends

### Access `model` before `update(...)`

Sometimes in an `actions` method we may want to access/read values from the `model`, perform some async operations, and only then actually `update()` the model. In such cases -- since with our setup above we can access `model` only via `update(...)` -- it may seem a waste to call `update` simply to retrieve-read-return the model, only to call `update()` again a few moments later to do the actual updates we want.

We could address this in different ways: a) modify `createActions()` to accept and closure over model as we did earlier, b) have `view` pass `model` as a first-argument to the `actions` method that needs it, c) in the `actions` method, simply call `update` twice, once to retrieve/read the model, once to retrieve/modify it.

From brief [discussion](https://gitter.im/foxdonut/meiosis?at=593c11c37503e2b7062d18bf) with foxdonut, Meiosis' creator, I'm persuaded to adopt the "c" option from above -- simply call `update` twice, once to retrieve/read the model, once to retrieve/modify it, and let Mithril do its job of not re-rendering if not needed. Here's a sample snippet:

```javascript
// ...

function createActions(update, dataApi) {
    return {
        someOperation : someOperation
        // more exported functions ...
    }

    function someOperation() {
        update(function(model) {
            var val = model.someVal
            dataApi.fetchSomeVal(val)   // async
                .then(function(data) {
                    model.someVal = data
                    return model        // return modified
                })
            return model                // <--- unmodified
        })
    }
}
```

Of course, we don't need to nest `update`s physically and are free to rearrange that code -- perhaps with promises, or with an ordinary `setTimeOut(..., 0)` like so:

```javascript
// ...

    function someOperation() {
        update(function(model) {
            var val = model.someVal
            setTimeOut(function() {     // async, at end of job-queue
                fetchSomeVal(val)
            }, 0)
            return model
        })

        function fetchSomeVal(val) {
            dataApi.fetchSomeVal(val)   // async
                .then(function(data) {
                    update(function(model) {
                        model.someVal = data
                        return model
                    })
                })
        }
    }
```

## TLDR / Conclusion

Using Meiosis with our basic app structure is easy. See the code listing [here](#adding-meiosis)