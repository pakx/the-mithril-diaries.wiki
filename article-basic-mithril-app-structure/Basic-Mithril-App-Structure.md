# Basic Mithril App Structure

This is part of a [series of articles](Home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This is not a basic Mithril tutorial -- for that please see this excellent [introduction](https://mithril.js.org/index.html#introduction).

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
- [Single Application-level Model](#single-application-level-model)
- [Single-Point-of-Entry Idempotent View](#single-point-of-entry-idempotent-view)
- [Consolidated App Actions](#consolidated-app-actions)
- [Putting It All Together](#putting-it-all-together)
- [Routing](#routing)
- Odds-and-Ends
    - [Touchpoints](#touchpoints)
    - [Singleton `view` vs `createActions()`](#singleton-view-vs-createactions)
    - [Easy Testability](#easy-testability)
    - [Immutability?](#immutability)
    - [Using External Resources](#using-external-resources)
    - [Initializing `model`](#initializing-model)
    - [_Everything_ in `model`?](#everything-in-the-model)
    - [i18n](#i18n)
    - [Does this Scale?](#does-this-scale)
    - [No components? _Really_?](#no-components-really)
    - [Extended Example](#extended-example)
- [TLDR / Conclusion](#tldr--conclusion)

## Introduction

This article reflects my current thoughts on structuring a SPA, here using Mithril (v1.x). While some of these thoughts stem from long-ago VB3 apps and their separation of concerns inspired by COM automation models, more recently they've been informed for [coming from Elm](Coming-From-Elm).

Component-based app development is in vogue, and its premise is seductive: start with an individual "thing" that can manage its own state and display; combine individual things to create bigger, more complex things, then snap *those* together into an application. All very well, except IMO a huge downside is data and logic that are often federated, and which for that reason often are less than easy to reason about.

For SPAs what I've come to prefer is *centralized* data and logic, which is what we'll explore here:

- the notion of app-as-data, and specifically of having a single "model" of the entire application
- a single view-function that, given that model, renders the user interface to reflect the state of that model
- a single entity that consolidates application behavior

_(Unidirectional data-flow is a sine qua non)_

To see these ideas in action we'll build a small app which has our 3 usual concerns: managing data, displaying a user interface, exposing defined behavior. Specifically our sample app will display a header, a footer, a _"Hello World"_ message, a button, and a count of the number of times the button is clicked. Clicking the button will also redisplay the message in caps.

We'll start off implementing an auto-re-rendered app using `m.mount()`. After which we'll also look at routing using `m.route()`.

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
    <title>Basic Mithril App Structure</title>
</head>
<body>
    <script src="app.js"></script>
</body>
</html>
```

## Single Application-level Model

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
            }
        } 
    )
})
```

## Single-Point-of-Entry Idempotent View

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

We can see immediately that `view()` can be made more modular, and broken out into sub-views. Let's do that, but also encaspsulate that modularity in an IIFE (note the `return view` toward its end); using ES6 or CommonJS modules would be another way to modularity/encapsulation.

While we're at it we'll also pass that app-model into the view function (to then pass as necessary to sub-views) so that the view operate on passed-in data rather than reach out and access a global variable. Thus we now have:

```javascript
// app.js

window.addEventListener("DOMContentLoaded", function(){
    m.mount(document.body, view(model))
})

var model = {
    msg: "Hello, world!"
    , clickCount: 0
}

var view = (function () {

    function view(model) {
        return vwApp(model)
    }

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

    return view // <-- the only "exported" function
})()
```

## Consolidated App Actions

See that `model.clickCount += 1` in the preceding code? That's really application behavior/logic, and similar to what we did with `view()` let's extract/consolidate that too into a single entity. Since these actions operate on the model, and we'd like to pass in a model as we do with `view()`, let's set up something to allow for that:

```javascript
// ...

function createActions(model) {
    return {
        onButtonClick: onButtonClick
    }

    function onButtonClick() {
        model.clickCount += 1 
        model.msg = model.msg.toUpperCase()
    }
}
```

## Putting It All Together

Now that we've encapsulated the model, view, and actions into discrete entities, let's put them all together. Essentially we'll set up an initial model, create an actions object, then pass both those into the view. We'll also wrap that initial bare `var model = {...}` into a `createModel()` function, which can help if our initial model setup is more involved.

I choose to use a `main()` function, which itself is called from `window.addEventListener("DOMContentLoaded", ...)`. YMMV.

###### Code Listing: putting it all together
```javascript
// app.js

window.addEventListener("DOMContentLoaded", main)

function main() {
    var model = createModel()
        , actions = createActions(model)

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
        onButtonClick: onButtonClick
    }

    function onButtonClick() {
        model.clickCount += 1 
        model.msg = model.msg.toUpperCase()
    }
}

var view = (function () {

    function view(model, actions) {
        return vwApp(model, actions)
    }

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
                , { onclick: actions.onButtonClick }
                , "Click Me"
            )
        )
    }

    function vwFooter() {
        return m(".footer", "(FOOTER)")
    }

    return view // <-- the only "exported" function
})()
```

Notice the sequence of events, and the resulting unidirectional data flow:

1. we start with a model
1. based on that model we render a view
1. user interactions with the view -- and more generally any outside input -- is sent to an `actions` object
1. based on that input the `actions` object updates the model

... and we're back to step 1!

![Unidirectional Data Flow](images/unidirectional-data-flow.png "Unidirectional data flow")

## Routing

Let's look at handling routing with the  app structure we've built. Our strategy will be to represent changes in the route as changes in the model ... then to continue as before by using that model to render a view.

Specifically, we'll use `m.route()` and a [RouteResolver](https://mithril.js.org/route.html#routeresolver), in [`routeResolver.onmatch`](https://mithril.js.org/route.html#routeresolveronmatch) (which we can consider "outside input") we'll call a method of the `actions` object, the `actions` object will update `model` ... which will then be rendered by `view()`.

As an example we'll create a small new app which will display a "FRUITS" or "VEGETABLES" pane depending on whether we're on a "/fruits" or "/vegetables" route. We'll use the same `index.html` from above. Here's `app.js`:

_Note: `createRouteResolver()` isn't needed, of course -- we could as well write a RouteResolver  by hand._

###### Code Listing: routing

```javascript
// app.js

var settings = {
    paths : ["fruits", "vegetables"]
}

window.addEventListener("DOMContentLoaded", main)

function main() {
    var model = createModel(settings)
        , actions = createActions(model)
        , routeResolver = createRouteResolver(model, actions)
        , defaultRoute = "/" + settings.paths[0]

    m.route(document.body, defaultRoute, routeResolver)
}

function createModel(settings) {
    return {
        paths: settings.paths.slice()
        , routeName: undefined
    }
}

function createActions(model) {
    return {
        onNavigateTo: onNavigateTo
    }

    function onNavigateTo(routeName, params) {
        model.routeName = routeName
    }
}

function createRouteResolver(model, actions) {
    return model.paths.reduce(function(acc, itm) {
        acc["/" + itm] = {
            onmatch: function(params, route) {
                actions.onNavigateTo(itm, params)
            }
            , render: function() {
                return view(model, actions)
            }
        }
        return acc
    }, {})
}

var view = (function () {

    function view(model, actions) {
        return vwApp(model, actions)
    }

    function vwApp(model, actions) {
        return m(".app"
            , vwHeader(model)
            , model.routeName == "fruits"
                ? vwFruits(model)
                : vwVegetables(model)
        )
    }

    function vwHeader(model) {
        return m(".nav"
            , model.paths.map(function(itm) {
                return [
                    m("a"
                        , {href: "/" + itm, oncreate: m.route.link}
                        , itm
                    )
                    , " "
                ]
            })
        )
    }

    function vwFruits(model) {
        return m(".fruits", "FRUITS" )
    }

    function vwVegetables(model) {
        return m(".vegetables", "VEGETABLES")
    }

    return view
})()
```

What if our routes also had route- and maybe even query-params? As a contrived example let's say the `/fruits` and `/vegetables` routes have `:name` and `:color` respectively as optional route params, and `qty` in each case as a query param. Here's `app.js`:

###### Code Listing: routing + params

```javascript
// app.js

window.addEventListener("DOMContentLoaded", main)

function main() {
    var settings = {
        paths : [
            {name: "fruits", route: "/fruits"}
            , {name: "fruits-name", route: "/fruits/:name"}
            , {name: "vegetables", route: "/vegetables"}
            , {name: "vegetables-color", route: "/vegetables/:color"}
        ]
    }
    , model = createModel(settings)
    , actions = createActions(model)
    , routeResolver = createRouteResolver(model, actions)
    , defaultRoute = settings.paths[0].route

    m.route(document.body, defaultRoute, routeResolver)
}

function createModel(settings) {
    return {
        paths: settings.paths.slice()
        , routeName: undefined
        , params: undefined
    }
}

function createActions(model) {
    return {
        onNavigateTo: onNavigateTo
    }

    function onNavigateTo(routePattern, params) {
        var routeName = routePattern.split("/")[1]
        model.routeName = routeName
        model.params = params
    }
}

function createRouteResolver(model, actions) {
    return model.paths.reduce(function(acc, itm) {
        acc[itm.route] = {
            onmatch: function(params, route) {
                actions.onNavigateTo(itm.route, params)
            }
            , render: function() {
                return view(model, actions)
            }
        }
        return acc
    }, {})
}

var view = (function () {

    function view(model, actions) {
        return vwApp(model, actions)
    }

    function vwApp(model, actions) {
        return m(".app"
            , vwHeader(model)
            , model.routeName == "fruits"
                ? vwFruits(model)
                : vwVegetables(model)
        )
    }

    function vwHeader(model) {
        var sampleParams = {
            "/fruits/:name" : "/fruits/apple"
            , "/vegetables/:color" : "/vegetables/green"
        }

        return m(".nav"
            , model.paths.map(function(itm, idx) {
                var href = (sampleParams[itm.route] || ("/" + itm.name))
                        + "?qty=" + (idx + 1)
                return [
                    m("a"
                        , {href: href, oncreate: m.route.link}
                        , itm.name
                    )
                    , " "
                ]
            })
        )
    }

    function vwFruits(model) {
        return m(".fruits"
            , "FRUITS"
            , m("", JSON.stringify(model.params))
        )
    }

    function vwVegetables(model) {
        return m(".vegetables"
            , "VEGETABLES"
            , m("", JSON.stringify(model.params))
        )
    }

    return view
})()
```

Also see the [Extended Example](#extended-example) referenced below.

## Odds-and-Ends

### Touchpoints

Points to have in mind:

- sync-ing route-to-model starts with routeResolver-`onmatch()` calling `actions.onNavigateTo(...)`. What we pass as arguments depends on our routes and needs -- recall that for the first routing example above we passed what amounted to the route name ("fruits", "vegetables"), and for the routing + params example we passed the route-pattern ("/fruits", "/fruits/:name", etc). The rule of thumb is to pass in something that lets `onNavigateTo()` uniquely identify the route, thereby figure out expected params, and set model state. (BTW, while it's possible for `actions.onNavigateTo()` to get route information by calling `m.route.get()` directly, we'll prefer to pass in that information.)

### Singleton `view` vs `createActions()`

Why is that `view` function generated via `var view = (function(){...})()`? Simply because it simulates `view` being exported from a separate module, because we need just the one single/ton view function, and because we don't care _when_ exactly that view function is created as long as we create/get a `view()` function that, given a model, renders a UI that reflects that model.

On the other hand while we need just a single `actions` object, and while we could rig up a similar `var actions = (function(){...})()` construct, it's easier to create `actions` via a `createActions()` function that we can call explicitly once we've prepped the initial model that will be passed in (and closured over).

For that matter should the `actions` object closure over the model? It needn't -- the model could be set as a property, or passed in as a first-argument to individual action methods, and it's arguably cleaner that way, even. I just find this easier ... plus it offers some superficial structural similarity to Meiosis-managed models, which we'll look at later.

### Easy Testability

Note that the `model`-`actions` pair (or as in our case above the `actions` object that closures over the `model`) makes for fabulously easy testing: we create an initial model, create an actions object ... then call various methods of the `actions` object and check that the model is mutated as we expect. No view involved.

### Immutability?

Speaking of which, mutability hasn't bitten me yet but if immutability is your thing that, too, can be arranged: for example we could stash the `model` inside a "container" which has get/set methods, where `get`-ing the model from the container would give us a copy of the latest contained model. Internally the container could use streams magic to manage its contained model. Anyway, it's that model-container that we'd pass to `actions`, or with which we'd interact.

### Using External Resources

What about fetching external data, or generally working with external resources? My preference is to create a "data API" and to closure `actions` over that as well. Like so:

```javascript
window.addEventListener("DOMContentLoaded", main)

function main(){
    var settings = { apiHost: ...}
        , model = createModel()
        , dataApi = createDataApi(settings)
        , actions = createActions(model, dataApi)

    m.mount(document.body, view(model, actions))
}

// ...

function createDataApi(settings) {
    return {
        fetchUser : fetchUser
        // ... more exported methods
    }

    function fetchUser(id) {
        return m.request(
            // settings.apiHost ...
        )
    }
}

function createActions(model, dataApi) {
    return {
        onShowUserDetail : onShowUserDetail
        // ... more exported methods
    }

    function onShowUserDetail(id) {
        return dataApi.fetchUser(id)
            .then(function(data) {
                model.users[id] = data
            })
    }
}
```

### Initializing `model`

In the simple case when the initial `model` is defaulted to static values, something like the `createModel()` we've seen before should suffice. But what if `model` initialization needs external data? We may be tempted to do this in a lifecycle hook of a top-level component, but my preference is to express initialization outside the view, in the initial wiring. For example:

```javascript
window.addEventListener("DOMContentLoaded", main)

function main() {
    var model = createModel()
        , dataApi = createDataApi(settings)
        , actions = createActions(model, dataApi)

    actions.modelInitialize() // async

    m.mount(document.body, view(model, actions))
}

//...
```

`actions.modelInitialize()` is async, which means `m.mount(...)` runs immediately and likely displays a view with UI elements but no data. Once `modelInitialize()` resolves, the view automatically re-renders with fetched/initialized data.

### _Everything_ in `model`?

My current thinking is yes, everything -- both domain data (items, users, what have you), _and_ state data (_is a panel expanded?_ _which tab is selected?_ perhaps even _is a tooltip visible?_). Each could be in a named sub-section of `model`. See also [What is a View Model](http://lhorie.github.io/mithril-blog/what-is-a-view-model.html), and [Mapping view models](http://lhorie.github.io/mithril-blog/mapping-view-models.html)

### i18n

Not directly affected by this app structure, really. Just arrange for `view()` to get its labels and messages from a "culture pack", which could be a simple POJO of keys to culture-specific messages and functions.

### Does this Scale?

Don't know. Haven't done any recent "big" apps, and don't know if this structure breaks. If it comes to that I'd explore modularity and load-on-demand.

### No components? _Really_?

Time to disambiguate, and let's use the Mithril definition of [component](https://mithril.js.org/#components) to concretize things: what I don't care for is components used as a unit of app-modularity, especially when used to hold state and to express behavior. Using components as a view-only mechanism is just fine, and in fact in the `m.mount()` examples above `vwApp()` by necessity creates/returns a component.

### Extended Example

See [mithril-hn-basic](https://github.com/pakx/mithril-hn-basic) for a basic version of the [Hacker News App](https://hnpwa.com/), less the "progressive" part, that uses `m.route()`/is route-aware, uses initial settings, accesses external resources, and is structured just as we've explored here. The following image shows its code outline.

![Mithril-HN-Basic code outline](images/mithril-hn-basic-outline.PNG "Mithril-HN-Basic code outline")

## TLDR / Conclusion

TLDR, the basic SPA/app structure: a single model that represents the entire application, a single view-function that renders a UI based on that model, a single entity that represents app behavior -- all wired together.

```javascript
// Create separate model, actions, view
var model = createModel()               // model-object
    , actions = createActions(model)    // actions-object
    , view = function(){...}            // view-function

// Wire them together
m.mount(document.body, view(model, actions))
```

Of different ways to structure an app, this is one that's served me well ... thus far.