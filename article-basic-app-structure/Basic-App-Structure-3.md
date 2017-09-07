# Basic Elm-Like App Structure (BELAS)

This is PART III of the article on [Basic Elm-Like App Structure (BELAS)](Basic-App-Structure).

## PART III: odds-and-ends

- [No components, like, *really*?](#no-components-like-really)
- [Testability](#testability)
- [Immutability?](#immutability)
- [*Everything* in `model`?](#everything-in-model)
- [Initializing `model`](#initializing-model)
- [External Resources](#external-resources)
- [App-Structure Variations](#app-structure-variations)
- [Using ES6 Modules](#using-es6-modules)
- [Does this Scale?](#does-this-scale)
- Extended Examples
    - [Hacker News Reader](#hacker-news-reader)
    - [Mithril Real World](#mithril-real-world)

## No components, like, *really*?

Time to disambiguate, and let's use the Mithril definition of [component](https://mithril.js.org/#components) to concretize things: it's fine to use components as a view-mechanism, even using local and transient state applicable only to themselves. What I don't care for is components used to drive application behavior, such as using lifecycle events to initiate authentication, to fetch data, etc.

## Testability

Note that the `model`-`actions` pair (or in our case the `actions` object that closures over `model`) makes for fabulously easy testing: we create an initial model, create an actions object ... then call various methods of the `actions` object and check that the model is mutated as we expect. No view involved, and no reliance on view-component lifecycle events to "drive" the app.

## Immutability?

Speaking of mutating the model, mutability hasn't bitten me yet but if immutability is your thing it can be arranged: for example we could stash the `model` inside a "container" or `modelManager` with get/set methods, where `get`-ing the model from the container could give us a copy of the latest contained model. The container could use streams and other fun magic internally. It's that container that we'd pass to `actions`, or with which we'd interact.

Another approach could be to use javascript [proxies](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) when they're widely enough available.

## *Everything* in `model`?

My current thinking is yes, everything -- both domain data (items, users, what have you), *and* state data (*is a panel expanded?* *which tab is selected?* perhaps even *is a tooltip visible?*). Each could be in a named sub-section of model: `model.users`, `model.viewstate`, etc.

In some cases -- for local and transient data such as the border-style of a momentarily-depressed button -- an alternative to `model.viewstate` could be Mithril's [`vnode.state`](https://mithril.js.org/vnodes.html#structure).

See also [What is a View Model](http://lhorie.github.io/mithril-blog/what-is-a-view-model.html), and [Mapping view models](http://lhorie.github.io/mithril-blog/mapping-view-models.html).

## Initializing `model`

In the simple case when the initial `model` is defaulted to static values, something like the `createModel()` we've seen before should suffice. But what if `model` initialization needs external data? We may be tempted to do this in a lifecycle hook of a top-level component, but my preference is to express initialization outside the view, in the initial wiring. For example:

```javascript
window.addEventListener("DOMContentLoaded", main)

function main() {
    var model = createModel()
        , dataApi = createDataApi(settings)
        , actions = createActions(model, dataApi)
        , view = createView()

    actions.modelInitialize() // async

    m.mount(document.body, view(model, actions))
}

//...
```

`actions.modelInitialize()` is async, which means `m.mount(...)` runs immediately and likely displays a view with UI elements but no data. Once `modelInitialize()` resolves, the view automatically re-renders with fetched/initialized data.

## External Resources

What about fetching external data, or generally working with external resources? My preference is to create a "data API" and to closure `actions` over that as well. Like so:

```javascript
window.addEventListener("DOMContentLoaded", main)

function main(){
    var settings = { apiHost: ...}
        , model = createModel()
        , dataApi = createDataApi(settings)
        , actions = createActions(model, dataApi)
        , view = createView()

    m.mount(document.body, view(model, actions))
}

// ...

function createDataApi(settings) {
    return {
        fetchUser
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
        onShowUserDetail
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

## App-Structure Variations

Our 3 core concerns are model, actions, view, and entire applications can be built around just that. Often though we'll want to abstract/encapsulate functionality -- such as `dataApi` above, which would otherwise live in actions -- and this brings us to variations on our app structure. Mostly this just shifts around code, or otherwise rearranges responsibilities.

- `services` : we already looked at interacting with remote data via a `dataApi` object. We may have similar objects, or "services", for authentication, local storage, what have you. When we have several of these we may want to collect them up in a `services` object, like so:
    ```javascript
    function main() {
        var settings = getSettings()
            , model = createModel(settings)
            // ... more
            , dataApi = createDataApi(settings)
            , modelMgr = createModelManager(model)
            , authMgr = createAuthManager(modelMgr)
            , L10nMgr = createL10nManager(model) // or modelMgr
            , services = {modelMgr, authMgr, L10nMgr}
            , actions = createActions(services)
            , view = createView(services)

        // ... more
    }

    function createActions(services) {
        var modelMgr = services.modelMgr
            , authMgr = services.authMgr

        return {
            // ... exported functions
        }
    }

    function createView(services) {
        var L10nMgr = services.L10nMgr

        return vwApp

        function vwApp(model, actions) {/*...*/}
        // ... more
    }
    ```

- `viewMgr` : similar to supporting the `actions` object with `dataApi` et al, we may want to declutter the view by moving some of its heavy lifting into, say, a "view manager" object. Something like so:
    ```javascript
    function main() {
        var //...
            , view = createView(model, actions)

        // ... more
    }

    function createView(mdl, acts) {
        var viewMgr = createViewManager(mdl, acts)

        return vwApp

        function vwApp(model, actions) {/*...*/}
        // ... more
    }
    ```
    Whether `viewMgr` needs access to `model` and `actions` depends on our specific scenario. Note that we pass them to `createView()` as `mdl` and `acts` so their names don't clash with names of params to `vwApp()`. Here clashing isn't the issue -- the outer-scope variables would be shadowded -- it's to minimize the chance that we thence meant to but don't pass `model` to a sub-view, so the sub-view uses the "model" from the outer scope (i.e. the arg passed to `createView`), which would still work for referencing the same model, but would be working for the wrong reasons. That said, this little storm in a teacup comes into play only with the sort of closured view-functions we've been using, and would be obviated by a module-ing system.

## Using ES6 Modules

Using a module-ing system is a useful addition, and we may as well use ES6 modules since they're standard enough. At minimum I'd place each of model, actions, view concerns into separate modules, and default-export their respective `create...()` functions. In case of actions and view, modules ease the "pressure" of physically containing functions and sub-views inside a long factory function.

For a demo project of our basic app structure as ES6 modules, bundled using Rollup, with Mithril itself still served from a CDN, see [here](https://github.com/pakx/the-mithril-diaries/tree/master/src/app-structure-as-es6-modules)

## Does this Scale?

(In short, yes. Reasoning/examples TBD.)

## Extended Examples

### Hacker News Reader

This is a basic version of the [Hacker News App](https://hnpwa.com/), less the "progressive" part, that is route-aware/uses `m.route()`, uses initial settings, accesses external resources, and is structured just as we've explored here.

See [mithril-hn-basic](https://github.com/pakx/mithril-hn-basic).

The following image shows its code outline.

![Mithril-HN-Basic code outline](/pakx/the-mithril-diaries/wiki/article-basic-app-structure/images/mithril-hn-basic-outline.PNG "Mithril-HN-Basic code outline")

### Mithril Real World
(TBD)