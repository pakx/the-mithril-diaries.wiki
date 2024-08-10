# Basic Elm-Like App Structure (BELAS)

## PART I: deriving the app structure

## [PART II: routing](belas-2)

## [PART III: Odds-and-Ends](belas-3)

---

## **Model**: single app-level model

We already know our app needs to track 2 bits of data: the message to display, and the number of times the button is clicked. Thus at minimum we have:

```javascript
let msg = "Hello, world!"
    , clickCount = 0
```

Combining that into a single "model" we have:

```javascript
let model = {
    msg: 'Hello, world!'
    , clickCount: 0
}
```

And that's all we need for a model: a simple no accessors, no smart-methods, no nothing, dumb-as-rocks POJO. In the next section we'll use this to build our UI.

---

Continue to [**View**: single-point-of-entry idempotent view](belas-1-view#view-single-point-of-entry-idempotent-view)
