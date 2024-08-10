# Model-Management with Meiosis

This is part of a [series of articles](Home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This is not a basic Mithril tutorial -- for that please see this excellent [introduction](https://mithril.js.org/index.html#introduction).

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
- [Basic Elm-Like App Structure (BELAS)](#basic-elm-like-app-structure-belas)
- [Adding Meiosis](#adding-meiosis)
  - [code listing: basic setup](#code-listing-basic-setup)
- [Adding `actions`](#using-actions)
- [Sample app](#sample-app)
  - [code listing: html template](#code-listing-html-template)
  - [code listing: Meiosis for model-management](#code-listing-meiosis-for-model-management)
- Odds-and-Ends
  - [access `model` before `update(...)`](#access-model-before-update)

## Introduction

In this article we'll look into using Meiosis (TODO: link to foxdonut's Meiosis pattern) for model-management. We'll be building on our [BELAS](belas) app structure, so please read that article if you haven't already. 

## Basic Elm-Like App Structure (BELAS)

As a reminder our basic app structure, detailed [here](Basic-App-Structure), is essentially this:

```javascript
// Create separate model, actions, view
var model = createModel()
    , actions = createActions(model)
    , view = createView()

// Wire them together
m.mount(document.body, view(model, actions))
```

## Adding Meiosis

Adding Meiosis for model-management is straightforward, at least in the sense of adding the actual boilerplate lines of code. For how Meiosis works please see this prior article: (TODO: add link, foxdonut's "Meiosis" pattern), and this section in the Meiosis docs: [Quick Introduction to Streams](https://github.com/foxdonut/meiosis/wiki/Quick-Intro-to-Streams).

### code listing: basic setup

```javascript
// Create separate model, actions, view + Meiosis boilerplate
var model = createModel()
    , update = m.stream()               // stream of updates
    , models = m.stream.scan(           // stream of models
        function(mdl, mdlUpdate) {return mdlUpdate(mdl)}, model, update
    )
    , actions = createActions(update)
    , view = createView()

// Wire them together
models.map(function(model) {m.render(document.body, view(model, actions))})
```

## Using `actions`

While without Meiosis `actions` closures over `model`, with Meiosis it closures over the `update` stream set up by Meiosis boilerplate. If a method `actions.onButtonClick()` needs to increment a property `model.clickCount`, here's how we'd do it:

```javascript
//...

function createActions(update) {
    return {
        onButtonClick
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

Using Meiosis let's rebuild our sample app from [here](Basic-App-Structure#code-listing-putting-it-all-together): specifically, a sample app that displays a UI consisting of a header, a footer, a *"Hello World"* message, a button, and a count of the number of times the button is clicked. Clicking the button increments the counter, and displays the message in caps.

Here's the HTML. Note the script reference to `http://.../stream.js`.

### code listing: HTML template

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

### code listing: Meiosis for model-management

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
        , view = createView()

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
        inIncrease: inIncrease
    }

    function inIncrease() {
        update(function(model) {
            model.clickCount += 1 
            model.msg = model.msg.toUpperCase()
            return model
        })
    }
}

function createView() {
    
    return vwApp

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
                , { onclick: actions.inIncrease }
                , "Click Me"
            )
        )
    }

    function vwFooter() {
        return m(".footer", "(FOOTER)")
    }
}
```

Notice that our app structure is still the same, we still have unidirectional data flow, and we gain fine-grain control over UI-rendering (because a VDOM build/diff happens only when we call `update`, and any redrawing happens via Meiosis-invoked `m.render()`)

Here's a [Flems of this code](https://goo.gl/XHVgCG)
<br/>Here's the [src](https://github.com/pakx/the-mithril-diaries/tree/master/src/model-management-with-meiosis)

## Odds-and-Ends

### Access `model` before `update(...)`

Sometimes in an `actions` method we may want to access/read values from the `model`, perform some async operations, and only then actually `update()` the model. In such cases -- since with our setup above we can access `model` only via `update(...)` -- it may seem a waste to call `update` simply to retrieve-read-return the model, only to call `update()` again a few moments later to do the actual updates we want.

We could address this, for example, by having `view` pass `model` as a first-argument to the `actions` method that needs it.

From [brief discussion](https://gitter.im/foxdonut/meiosis?at=593c11c37503e2b7062d18bf) with foxdonut, Meiosis' creator, I'm persuaded simply to call `update` twice, once to retrieve/read the model, once to retrieve/modify it, and let Mithril do its job of not re-rendering if not needed. Here's a sample snippet:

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

Of course, we don't need to nest `update`-s physically and are free to rearrange that code -- perhaps with promises, or with an ordinary `setTimeout(..., 0)` like so:

```javascript
// ...

    function doSomething() {
        update(function(model) {
            var val = model.someVal
            setTimeout(function() {     // async, at end of job-queue
                fetchSomeVal(val)
            }, 0)
            return model
        })

        function fetchSomeVal(val) {
            dataApi.fetchSomeVal(val)
            .then(function(data) {      // async
                update(function(model) {
                    model.someVal = data
                    return model
                })
            })
        }
    }
```

----------
Continue to [Model- and Route-Management with Meiosis](Model-and-Route-Management-with-Meiosis)
