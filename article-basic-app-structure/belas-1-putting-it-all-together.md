# Basic Elm-Like App Structure (BELAS)

## PART I: deriving the app structure

## [PART II: routing](belas-2)

## [PART III: Odds-and-Ends](belas-3)

## Putting It All Together

So far we've encapsulated the model, view, and actions into discrete entities. To put them all together we:

- create a model
- create an actions object (to which we pass model)
- create a view (which uses model + actions to do its thing)

### code listing: putting it all together

```javascript
let mdl = createModel()
, actions = createActions(mdl)
, view = createView()

window.addEventListener('DOMContentLoaded', () => {
    m.mount(document.body, view(mdl, actions))
})

function createModel() {
    return {
        msg: 'Hello, world!'
        , clickCount: 0
    }
}

function createActions(model) {
    return {
        onClick
    }

    function onClick() {
        model.clickCount += 1
        model.msg = model.msg.toUpperCase()
    }
}

function createView() {
    return vwApp

    function vwApp(model, actions) {
        return {
            view: vnode => m('.app'
                , vwHeader()
                , vwBody(model, actions)
                , vwFooter()
            )
        }
    }

    function vwHeader() {
        return m('.header', '(header)')
    }

    function vwBody(model, actions) {
        return m('.body'
            , m('.msg', model.msg)
            , m('.clickCount', model.clickCount)
            , m('button'
                , {onclick: actions.onClick}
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

Notice the sequence of events, and the resulting unidirectional data flow:

1. we start with a model
1. we render a view based on that model
1. user interactions with the view -- and more generally any outside input -- calls `actions` methods
1. `actions` methods update the model

... and we're back to step 1

![Unidirectional Data Flow](./images/unidirectional-data-flow.png "Unidirectional data flow")

In the next section we'll see how to organize our code into modules.

---

Continue to [Modules-Modules-Modules](belas-1-esm#modules-modules-modules)
