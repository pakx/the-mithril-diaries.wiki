# Basic App Structure

This is part of a [series of articles](Home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This is not a basic Mithril tutorial -- for that please see this excellent [introduction](https://mithril.js.org/index.html#introduction).

This article is split into 3 parts, as follows:

## PART I: deriving the basic app structure

- [Introduction](#introduction)
    - [Code Listing: Elm app structure](#code-listing-elm-app-structure)
    - [Code Listing: HTML template](#code-listing-html-template)
- [**Model**: single app-level model](#model-single-app-level-model)
    - [Code Listing: `model` + everything else](#code-listing-model-everything-else)
- [**View**: single-point-of-entry idempotent view](#view-single-point-of-entry-idempotent-view)
    - [Code Listing: `model` + `view` + everything else](#code-listing-model-view-everything-else)
- [**Actions**: consolidated app actions](#actions-consolidated-app-actions)
    - [Code Listing: ... `actions`](#code-listing-actions)
- [Putting It All Together](#putting-it-all-together)
    - [Code Listing: putting it all together](#code-listing-putting-it-all-together)

## [PART II: routing](Basic-Mithril-App-Structure-2)

## [PART III: odds-and-ends](Basic-Mithril-App-Structure-3)

<hr/>

## Introduction

This article reflects my current thoughts on structuring a SPA, here using Mithril (v1.x). While some of this stems from long-ago VB3 apps and their separation of concerns inspired by COM automation models, more recently it's been informed for [coming from Elm](Coming-From-Elm).

Component-based app development is in vogue, and its premise is seductive: start with an individual "thing" that can manage its own state and display; combine individual things to create bigger, more complex things, then snap *those* together into an application. All very well, except IMO a huge downside is data and logic that are often federated, and which for that reason are often less than easy to reason about.

For SPAs what I've come to prefer is *centralized* data and logic, which is what we'll explore here:

- the notion of app-as-data, and specifically of having a single "model" of the entire app
- a single view-function that, given that model, renders the user interface to reflect the state of that model
- a single entity that consolidates app behavior

*(Unidirectional data-flow is a sine qua non)*

What we'll end up with is an app structure that has 3 clearly-separated concerns -- model, view, actions -- that are then recombined in near-formulaic manner à la Elm:

###### Code Listing: Elm app structure
```elm
-- Main.elm
module Main exposing (..)

import Html

import Effekts exposing (..)
import Init exposing (init)
import Types exposing (..)
import Update exposing (..)
import View exposing (view)


main : Program Never Model Msg
main =
    Html.program
        { init = init
        , update = update
        , view = view
        , subscriptions = subscriptions
        }
```

To see these ideas in action we'll build a small app which has our 3 usual concerns: managing data, displaying a user interface, exposing defined behavior. Specifically our sample app will display a UI consisting of a header, a footer, a *"Hello World"* message, a button, and a count of the number of times the button is clicked. Clicking the button will also redisplay the message in caps.

We'll start off implementing an auto-re-rendered app using `m.mount()`. (In [PART II](Basic-Mithril-App-Structure-2) we'll look at routing using `m.route()`.)

Here's the HTML, which we'll use through the rest of this article:

###### Code Listing: HTML template
```html
<!--index.html-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width">
    <script src="https://unpkg.com/mithril/mithril.js"></script>
    <title>Basic App Structure</title>
</head>
<body>
    <script src="app.js"></script>
</body>
</html>
```

## **Model**: single app-level model

We already know our app needs to track 2 bits of data: the message to display, and the number of times the button is clicked. Thus at minimum we have:

```javascript
var msg = "Hello, world!"
    , clickCount = 0
```

Let's combine that into a single "model":

```javascript
var model = {
    msg: "Hello, world!"
    , clickCount: 0
}
```

That in hand, here's a first pass at UI-rendering JavaScript. (We're using Mithril's `m.mount()`, which automatically redraws the UI. Remember that it needs to be passed a [component](https://mithril.js.org/#components) rather than a [vnode](https://mithril.js.org/vnodes.html).

###### Code Listing: `model` + everything else
```javascript
// app.js
var model = {
    msg: "Hello, world!"
    , clickCount: 0
}

window.addEventListener("DOMContentLoaded", function(){
    m.mount(document.body
        , { view: function() {
                return m(".app"
                    , m(".header", "(HEADER)")
                    , m(".body"
                        , m(".msg", model.msg)
                        , m(".clickCount", model.clickCount)
                        , m("button"
                            , { onclick: function() {
                                    model.clickCount += 1 
                                    model.msg = model.msg.toUpperCase()
                                }
                            }
                            , "Click Me"
                        )
                    )
                    , m(".footer", "(FOOTER)")
                )
            }//view
        }//component
    )
})
```

Here's a [Flems version of this code](http://tinyurl.com/y9koqrlw).

## **View**: single-point-of-entry idempotent view

Similar to what we did with the model, let's collect/extract that soup of UI-rendering `m()` calls into a single `view()` function. `app.js` now looks like this:

```javascript
// app.js

window.addEventListener("DOMContentLoaded", function(){
    m.mount(document.body, view())
})

var model = {
    msg: "Hello, world!"
    , clickCount: 0
}

function view() {
    return {
        view: function() {
            return m(".app"
                , m(".header", "(HEADER)")
                , m(".body"
                    , m(".msg", model.msg)
                    , m(".clickCount", model.clickCount)
                    , m("button"
                        , { onclick: function() {
                                model.clickCount += 1 
                                model.msg = model.msg.toUpperCase()
                            }
                        }
                        , "Click Me"
                    )
                )
                , m(".footer", "(FOOTER)")
            )
        }
    }
}
```

We can see immediately that `view()` can be made more modular, and broken out into sub-views. Let's do that, using a `createView()` factory function that subsumes those sub-views so they don't clutter the global namespace; note the `return vwApp` toward its end, which is the view-function it returns to us. (In [PART III](Basic-Mithril-App-Structure-3) we'll talk about using ES6 modules.)

While we're at it let's also pass that app-model into the view function (to then pass as necessary to sub-views) so that the view operate on passed-in data rather than reach out and access a global variable. Thus we now have:

###### Code Listing: `model` + `view` + everything else
```javascript
// app.js

window.addEventListener("DOMContentLoaded", function(){
    var model = {
            msg: "Hello, world!"
            , clickCount: 0
        }
        , view = createView()

    m.mount(document.body, view(model))
})

function createView() {

    function vwApp(model) {
        return {
            view: function() {
                return m(".app"
                    , vwHeader()
                    , vwBody(model)
                    , vwFooter()
                )
            }
        }
    }

    function vwHeader() {
        return m(".header", "(HEADER)")
    }

    function vwBody(model) {
        return m(".body"
            , m(".msg", model.msg)
            , m(".clickCount", model.clickCount)
            , m("button"
                , { onclick: function() {
                        model.clickCount += 1 
                        model.msg = model.msg.toUpperCase()
                    }
                }
                , "Click Me"
            )
        )
    }

    function vwFooter() {
        return m(".footer", "(FOOTER)")
    }

    return vwApp // <-- the only "exported" function
}
```

<hr>

*NOTE: Prior versions of this article showed the view created by/contained in an IFFE, as below. The `createView()` we now use is more versatile, and is congruent with other `create...()` functions, but the IFFE form is also effective and is still used in some examples in other articles.*

```javascript
function main() {
    var model = createModel()
        , actions = createActions(model)

    m.mount(document.body, view(model, actions))
}
// ...
var view = (function() {
    function vwApp() {/*...*/}
    return vwApp
})()
```

## **Actions**: consolidated app actions

See that `model.clickCount += 1` in the preceding code? That's app behavior/logic, and similar to what we did with `view()` let's extract/consolidate that too into a single entity. Since these actions operate on the model, and we'd like to pass in a model as we do with `view()`, let's set up something to allow for that:

###### Code Listing: ... `actions`
```javascript
// ...

function createActions(model) {
    return {
        onIncrease: onIncrease
    }

    function onIncrease() {
        model.clickCount += 1 
        model.msg = model.msg.toUpperCase()
    }
}
```

## Putting It All Together

Now that we've encapsulated the model, view, and actions into discrete entities, let's put them all together: set up an initial model, create an actions object, then pass both those into the view. We'll also wrap that initial bare `var model = {...}` into a `createModel()` function, which can help if our initial model setup is more involved.

I choose to use a `main()` function, which itself is called from `window.addEventListener("DOMContentLoaded", ...)`. YMMV.

###### Code Listing: putting it all together
```javascript
// app.js

window.addEventListener("DOMContentLoaded", main)

function main() {
    var model = createModel()
        , actions = createActions(model)
        , view = createView()

    m.mount(document.body, view(model, actions))
}

function createModel() {
    return {
        msg: "Hello, world!"
        , clickCount: 0
    }
}

function createActions(model) {
    return {
        onIncrease: onIncrease
    }

    function onIncrease() {
        model.clickCount += 1 
        model.msg = model.msg.toUpperCase()
    }
}

function createView() {

    function vwApp(model, actions) {
        return {
            view: function() {
                return m(".app"
                    , vwHeader()
                    , vwBody(model, actions)
                    , vwFooter()
                )
            }
        }
    }

    function vwHeader() {
        return m(".header", "(HEADER)")
    }

    function vwBody(model, actions) {
        return m(".body"
            , m(".msg", model.msg)
            , m(".clickCount", model.clickCount)
            , m("button"
                , { onclick: actions.onIncrease }
                , "Click Me"
            )
        )
    }

    function vwFooter() {
        return m(".footer", "(FOOTER)")
    }

    return vwApp
}
```

Here's a [Flems version of this code](http://tinyurl.com/y89679pv).

Notice the sequence of events, and the resulting unidirectional data flow:

1. we start with a model
1. based on that model we render a view
1. user interactions with the view -- and more generally any outside input -- is sent to an `actions` object
1. based on that input the `actions` object updates the model

... and we're back to step 1!

![Unidirectional Data Flow](/pakx/the-mithril-diaries/wiki/article-basic-mithril-app-structure/images/unidirectional-data-flow.png "Unidirectional data flow")

----------
Continue to [PART II](Basic-Mithril-App-Structure-2)