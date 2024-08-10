# Basic Elm-Like App Structure (BELAS)

## PART I: deriving the app structure

## [PART II: routing](belas-2)

## [PART III: Odds-and-Ends](belas-3)

## **Actions**: consolidated app actions

In the previous 2 sections we encapsulated data and UI; here we do similar for behavior.

Remember that `model.clickCount += 1` in the preceding code? That's behavior/logic that we can extract/consolidate into a single entity. We'll call this `actions`, it will be the only agent that changes our model, we'll create it (unsurprisingly) using a function called `createActions()`, and in fact we'll pass it the `model` we want it to manage:

### code listing: ... `actions`

```javascript
// ...

function createActions(model) {
    return {
        onClick
    }

    function onClick() {
        model.clickCount += 1
        model.msg = model.msg.toUpperCase()
    }
}
```

In the next section we'll see how this all comes together.

----------
Continue to [Putting It All Together](belas-1-putting-it-all-together#putting-it-all-together)
