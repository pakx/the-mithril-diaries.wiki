# Basic Elm-Like App Structure (BELAS)

This is part of a [series of articles](Home) describing aspects of how I've come to use [Mithril](https://mithril.js.org/). This isn't a basic Mithril tutorial -- for that please see Mithril's own excellent [introduction](https://mithril.js.org/index.html#introduction).

This article is split into 3 parts, as follows:

## PART I: deriving the app structure

## [PART II: routing](belas-2)

## [PART III: Odds-and-Ends](belas-3)

## **View**: single-point-of-entry idempotent view

We use our model from the [previous section](belas-1-model#model-single-app-level-model), to build our first pass at a UI, using Mithril's `m.mount()` (which requires a [component][TBD]).

### code listing: `model` + UI-1

```javascript
let model = {
    msg: 'Hello, world!'
    , clickCount: 0
}

window.addEventListener('DOMContentLoaded', () => {
    m.mount(document.body, {
        view: vnode => m('.app'
            , m('.header', '(header)')
            , m('.body'
                , m('.msg', model.msg)
                , m('.clickCount', model.clickCount)
                , m('button'
                    , {
                        onclick: e => {
                            model.clickCount += 1
                            model.msg = model.msg.toUpperCase()
                        }
                    }
                    , 'Click Me'
                )
            )
            , m('.footer', '(footer)')
        ) // view
    })
})
```

### code listing: `model` + UI-2

Similar to what we did with the model, let's collect that soup of UI-rendering `m()` calls into a single `view()` function. Now we have this:

```javascript
window.addEventListener('DOMContentLoaded', () => {
    m.mount(document.body, view())
})

let model = {
    msg: 'Hello, world!'
    , clickCount: 0
}

function view() {
    return {
        view: vnode => m('.app'
            , m('.header', '(header)')
            , m('.body'
                , m('.msg', model.msg)
                , m('.clickCount', model.clickCount)
                , m('button'
                    , {
                        onclick: e => {
                            model.clickCount += 1
                            model.msg = model.msg.toUpperCase()
                        }
                    }
                    , 'Click Me'
                )
            )
            , m('.footer', '(footer)')
        ) // view
    }
}
```

### code listing: `model` + UI-3

Better, but we can make `view()` more modular so the structure of the resulting UI is easier understood. We do just that next, wrapping it all up in a `createView()` function. Note the `return vwApp`, which returns the component we pass to `m.mount()`

While we're at it let's wrap our model in a `createModel()` function (we'll see later why it's useful), and also pass `model` into the view function (to then pass as necessary to sub-views). The view thus operates on passed-in data rather than relying on a global variable. Thus we now have:

```javascript
let mdl = createModel()
, view = createView()

window.addEventListener('DOMContentLoaded', () => {
    m.mount(document.body, view(mdl))
})

function createModel() {
    return {
        msg: 'Hello, world!'
        , clickCount: 0
    }
}

function createView() {
    return vwApp

    function vwApp(model) {
        return {
            view: vnode => m('.app'
                , vwHeader()
                , vwBody(model)
                , vwFooter()
            )
        }
    }

    function vwHeader() {
        return m('.header', '(header)')
    }

    function vwBody(model) {
        return m('.body'
            , m('.msg', model.msg)
            , m('.clickCount', model.clickCount)
            , m('button'
                , {
                    onclick: function() {
                        model.clickCount += 1
                        model.msg = model.msg.toUpperCase()
                    }
                }
                , 'Click Me'
            )
        )
    }

    function vwFooter() {
        return m('.footer', '(footer)')
    }
}
```

Here's a [Flems of this code](TBD).

----------
Continue to [**Actions**: consolidated app actions](belas-1-actions#actions-consolidated-app-actions)
