# Model- and Route-Management with Meiosis

This is part of a [series of articles](Home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This is not a basic Mithril tutorial -- for that please see this excellent [introduction](https://mithril.js.org/index.html#introduction).

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
- [Adding Meiosis](#adding-meiosis)
- [Mithril Router Example Recreated](#mithril-router-example-recreated)
- Odds-and-Ends
    - [Touchpoints](#touchpoints)
    - [path-to-regexp.js](#path-to-regexpjs)
- [TLDR / Conclusion](#tldr--conclusion)

## Introduction

In prior articles in this series we looked at combining our [Basic App Structure](Basic-Mithril-App-Structure) with [Meiosis for model management](Model-Management-with-Meiosis). Please read those articles if you haven't already. In this article we'll look at using Meiosis for route-management as well.

Meiosis route-management has just 2 fundamental aspects: when the browser-navigated-to route changes, we modify the model to reflect that; when the the model changes to indicate a route to navigate to, we modify the browser-displayed route to reflect _that_. We already get the first aspect "for free" with the way we handle [routing in our basic app structure](Basic-Mithril-App-Structure#routing); the second aspect is handled by an additional piece of Meiosis boilerplate (namely `routeSync`, explained later).

As we've seen earlier adding Meiosis for model-management in our basic app structure is nearly noninvasive: ~ 3 lines of boilerplate, and change `actions` methods to use `update`.

Adding Meiosis for route-management is only a little more involved -- some more boilerplate and, more important, some details to wire together, mostly to do with `routeSync()`.

## Adding Meiosis

Let's use our app structure and recreate an example from Meiosis' documentation: [Mithril Router](https://github.com/foxdonut/meiosis/wiki/Mithril-Router). That Meiosis article explains how routing is effected, so here we'll look at our code snippets without much too commentary.

With our app-structure, here's the basic setup.

###### Code Listing: basic setup

```javascript
var settings = {
        routePrefix: "#"
        , defaultRoute: "/"
        , routesDesc: [
            {name:"Home", route: "/"}
            , {name:"Login", route: "/login"}
            , {name:"Item", route: "/item/:id"}
        ]
    }
    , model = createModel(settings)
    , update = m.stream()
    , actions = createActions(update)
    , view = createView()
    , routeResolver = createRouteResolver(model, actions, view)
    , models = m.stream.scan(
        function(mdl, mdlUpdate) {return mdlUpdate(mdl)}, model, update
    )
    , routeSync = createRouteSync(settings)
    , stub = document.createElement("div")

m.route.prefix(settings.routePrefix)

// on route change, fix up model
m.route(stub, settings.defaultRoute, routeResolver)

// on model change, fix up route
models.map(routeSync)

models.map(function(model) {m.render(document.body, view(model, actions))})

// ...
```

Lines `var model = ...` through `, routeResolver = ...` (except for `, update = ...`) we already know from [routing in our basic app structure](Basic-Mithril-App-Structure#routing).

Lines `, update = ...` `, models = ...`, and that last `models.map()` we know from [Meiosis for model management](Model-Management-with-Meiosis).

`m.route.prefix(...)` is standard Mithril.

What remains is this:

```javascript
var ...
    , routeSync = createRouteSync(settings)
    , stub = document.createElement("div")

// on route change, fix up model
m.route(stub, settings.defaultRoute, routeResolver)

// on model change, fix up route
models.map(routeSync)

// ...
```

Of these `stub` and `m.route()` are easier to understand -- to use `m.route()` we need to give it a DOM node onto which to draw the UI. As explained in the Meiosis article referenced above, we pass to `m.route()` a dummy, un-mounted DOM node, and a routeResolver that doesn't render anything (see routeResolver-`render: noRender` in the example in the next section) just so it can do its thing. What interests us is that on route changes it will invoke routeResolver-`onmatch()`.

The 2 lines that remain, `, routeSync = ...` and `models.map(routeSync)` are conceptually easy to understand -- `routeSync` is a function that accepts `model` as an argument and modifies the browser URL to reflect that model; `models.map(...)` applies `routeSync` every time `model` changes. The associated implementation isn't involved, either. Here's `createRouteSync()`:

```javascript
/// Returns a function that modifies browser URL to reflect model
function createRouteSync(settings) {
    var // {routeName -> route}
        name2Route = settings.routesDesc.reduce(
            function(acc, itm) {
                acc[itm.name] = itm.route;
                return acc;
            }, {}
        )
        // {route -> compiled-route}
        , routeCompile = settings.routesDesc.reduce(
            function(acc, itm) {
                acc[itm.route] = pathToRegexp.compile(itm.route);
                return acc;
            }, {}
        )

    return function (model) {
        var segment = name2Route[model.page] || settings.defaultRoute
            , route = routeCompile[segment](model.params)
        if (document.location.hash.substring(1) !== route) {
            window.history.pushState({}, "", settings.routePrefix + route)
        }
    }
}
```

Notice that the returned function a) gets from `model` the "page" to navigate to, b) calculates the actual route to navigate to, including interpolated route params, then c) if necessary, sets the browser location.

## Mithril Router Example Recreated

Here's our version of [Mithril Router](https://github.com/foxdonut/meiosis/wiki/Mithril-Router).

For a Flems version, see [here](https://goo.gl/fZTekk)

for the src, see [here](https://github.com/pakx/the-mithril-diaries/tree/master/src/model-and-route-management-with-meiosis)

Here's `index.html`:

_(Note: path-to-regexp-js is usually included via npm. Here we use a version from rawgit for demonstration only.)_

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width">
    <script src="https://unpkg.com/mithril@1.1.1/mithril.js"></script>
    <script src="https://unpkg.com/mithril@1.1.1/stream/stream.js"></script>
    <script src="https://rawgit.com/pakx/07e239842cf6bea44b71e39d200a6797/raw/73a47411a11446e35db74cc9702f7c32e2fe44a8/path-to.regexp.js"></script>
    <link rel="stylesheet" type="text/css" href="app.css">
    <title>Routing w/ Meiosis</title>
</head>
<body>
    <script src="app.js"></script>
</body>
</html>
```

Here's `app.css`:

```css
/* app.css*/
.active{background-color:yellow;font-weight:bold;}
ul.nav li {display:inline;margin-right:5px;}
```

And here's `app.js`:

```javascript
// app.js

window.addEventListener("DOMContentLoaded", main)

function main() {
    var settings = {
            routePrefix: "#"
            , defaultRoute: "/"
            , routesDesc: [
                {name:"Home", route: "/"}
                , {name:"Login", route: "/login"}
                , {name:"Item", route: "/item/:id"}
            ]
        }
        , model = createModel(settings)
        , update = m.stream()
        , actions = createActions(update)
        , view = createView()
        , routeResolver = createRouteResolver(model, actions)
        , models = m.stream.scan(
            function(mdl, mdlUpdate) {return mdlUpdate(mdl)}, model, update
        )
        , routeSync = createRouteSync(settings)
        , stub = document.createElement("div")

    m.route.prefix(settings.routePrefix)
    m.route(stub, settings.defaultRoute, routeResolver)
    models.map(routeSync)

    models.map(function(model) {m.render(document.body, view(model, actions))})
}

function createView(){
    
    function vwApp(model, actions) {
        return m(".app"
            , vwNav(model, actions)
            , vwPage(model, actions)
        )
    }

    function vwNav(model, actions) {
        var defaults = {
            "/item/:id" : "/item/42"
            , Item : { id: 42 }
        }
        return m("ul.nav"
            , model.routesDesc.map(function(itm) {
                var href = defaults[itm.route] || itm.route
                return m("li" + isActive(itm.name)
                    , m("a", {href: href, oncreate: m.route.link}, itm.name)
                )  
            })
            , model.routesDesc.map(function(itm) {
                var params = defaults[itm.name] || {}
                return m("li"
                    , m("button"
                        , { onclick: actions.onNavigateTo.bind(null, itm.name, params) }
                        , itm.name
                    )
                )  
            })
        )

        function isActive(page) {
            return model.page == page ? ".active" : ""
        }
    }

    function vwPage(model, actions) {
        return model.page == "Login" ? vwLogin(model, actions)
            : model.page == "Item" ? vwItem(model, actions)
            : vwHome(model, actions)
    }

    function vwHome(model, actions) {
        return m("div"
            , "Home Page"
            , " | ", vwExternalLink()
        )
    }

    function vwLogin(model, actions) {
        return m("div"
            , "Login Page"
            , " | ", vwExternalLink()
        )
    }

    function vwItem(model, actions) {
        return m("div"
            , "Item Page - viewing item " + model.params.id
            , " | ", vwExternalLink()
        )
    }

    function vwExternalLink() {
        return m("a[href='https://duckduckgo.com']", "DuckDuckGo")
    }

    return vwApp
}

function createModel(settings) {
    return {
        routesDesc : settings.routesDesc
        , page: undefined
        , params: {}
    }
}

function createActions(update) {
    return { 
        onNavigateTo : onNavigateTo
    }

    function onNavigateTo(routeName, params) {
        update(function(model) {
            model.page = routeName
            Object.assign(model.params, params)
            return model
        })
    }
}

function createRouteResolver(model, actions) {
    var noRender = function() { return null }
    return model.routesDesc.reduce(function(acc, itm) {
        acc[itm.route] = {
            onmatch: function(params, route) {
                actions.onNavigateTo(itm.name, params)
            }
            , render: noRender 
        }
        return acc
    }, {})
}

/// Returns a function that modifies browser URL to reflect model
function createRouteSync(settings) {
    var name2Route = settings.routesDesc.reduce(
            function(acc, itm) {
                acc[itm.name] = itm.route;
                return acc;
            }, {}
        )
        , routeCompile = settings.routesDesc.reduce(
            function(acc, itm) {
                acc[itm.route] = pathToRegexp.compile(itm.route);
                return acc;
            }, {}
        )

    return function (model) {
        var segment = name2Route[model.page] || settings.defaultRoute
            , route = routeCompile[segment](model.params)
        if (document.location.hash.substring(1) !== route) {
            window.history.pushState({}, "", settings.routePrefix + route)
        }
    }
}
```

## Odds-and-Ends

### Touchpoints

Points to have in mind:

- sync-ing route-to-model starts with routeResolver-`onmatch()` calling `actions.onNavigateTo(...)`. Here we pass `routeDesc.name` as the route identifier.  The rule of thumb is to pass in something that lets `onNavigateTo()` uniquely identify the route, thereby figure out expected params, and set model state.

- sync-ing model-to-route starts with `model` being modified, and `models.map(...)` calling `routeSync`. If the `model`-indicated route is different from the browser location, `routeSync` modifies the browser location. Thus to generate a new route to navigate to, `routeSync` needs to know a) how model stores the current route b) how to access model-stored route params c) the route prefix in use

### path-to-regexp.js

path-to-regexp.js is usually installed via npm, then require-d as a CommonJS module. Here we use a modified version served from rawgit.

### So Why Use `m.route`?

Good point -- it's using Mithril's `m.route()` that has us fiddle with `stub` and `noRender`, plus use an additional library such as `path-to-regexp` to build routes. As Meiosis documentation discusses in [Universal Router](https://github.com/foxdonut/meiosis/wiki/Universal-Router), we could obviate both by using a different routing library. That said ... my preference is to continue to use `m.route()`: one of the reasons I originally found Mithril attractive was due it being small and "complete" -- auto-redraw, routing, XHR -- and I'm loathe to add more libraries due minor annoyances.

## TLDR / Conclusion

Meiosis route-management has a few more details than Meiosis model-management, but it's still straightforward. For the basic setup see [here](#code-listing-basic-setup).